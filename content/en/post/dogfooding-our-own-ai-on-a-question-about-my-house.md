---
title: "I Tested Our AI on a Question About My Own Street"
description: "A level crossing near my home is being replaced. I asked our own AI what that means for the houses around it, the way a customer would. It fell short. I fixed what it was missing and tested it against a general AI on 40 scenarios. Most of what I learned was about data, and about answers you can check."
categories:
  - AI Engineering
tags:
  - AI Systems
  - AI Agents
  - Digital Twins
date: 2026-12-17 10:00:00
draft: false
---

## A question about my street

A rail level crossing in my part of town is going to be replaced, probably with a road bridge over the tracks. I wanted to know what that would mean for the houses around it.

I asked ChatGPT first. It found the news, explained the options and even sketched the road with some markup on it. But there was no real way to check that sketch or measure anything on it, so I couldn't tell whether it was right.

Then I asked the AI agent in my company's product the same thing, the way a customer would, on a map with nothing but aerial imagery loaded. The agent can search the web and write and run its own Python to work things out.

It did worse than ChatGPT. The answer took 168 seconds. It found the transport agency's old feasibility report, which describes the bridge option and says "several properties" would need to be acquired, but it never opened it. It drew nothing, saying that without an official footprint it couldn't estimate one. And while digging through that run I found something more basic: when the AI took a screenshot of the map, the picture went to the user and not to the AI. So it had been answering questions about a map it had never seen.

Working the question out by hand showed what it was missing. It needed to read the reports, pull public road, parcel and building data, do the geometry, and draw the result. It had no geometry library, no way to fetch parcel data, and a drawing tool that drew one shape at a time. While fixing that, I kept to one rule: any question like this should get an answer on the map that someone could check, and nothing could be hard-coded for my own crossing.

## The problems we solved

I made these fixes in our development environment, with an AI coding assistant writing most of the code.

### Stop the model copying coordinates

Drawing a bridge and the land around it can mean thousands of coordinates. At first the model copied every one of them by hand, from Python's output into the drawing tool. It was slow, and one wrong number put a shape in the wrong place. It was like a manager carrying every box across the warehouse instead of giving orders. Now Python sends the drawing straight to the map, and the model only says what to draw. The manager gives the orders, and a conveyor belt moves the boxes.

### Get the same answer every time

Is a property a full take (the whole property goes) or a partial take (only a strip of it)? There are rules for that. But the model wrote the code for those rules from scratch every time, a little differently each time, so the same question could get two different answers. Now it's one fixed, tested tool, and the model just uses it. Same question, same path.

### Put a PDF drawing on the map

The agency's plan shows exactly where the bridge goes, but it's only a drawing in a PDF, with no coordinates. It does show the houses nearby, though, and so does the real map, so the code lines the two up by the shapes of the buildings, the way you fit a jigsaw piece by its edges.

First it has to find the houses in the drawing. A plan is full of shapes: hatching, arrows, tinted lots. Houses are the ones that are nearly rectangles, so it picks the colour whose shapes are most rectangular. Then it turns both sides into pictures and tries a range of sizes, with an angle every 8 degrees. For each size and angle, an FFT finds the best shift in one go instead of testing every position. That gives a rough fit. To tighten it, it pairs each drawn house with the nearest real one, drops pairs that are too far apart or too different in size, solves for the scale, rotation and shift that best fit the pairs, and repeats with a stricter distance each time, from 20 m down to 5 m.

The first version matched the whole plan at once. Over a wide area, a small error in scale pushed the edge buildings off, and on one crossing only 47 of 185 buildings matched. The fix was to start from the buildings in the middle, where it's surest, and grow outwards. On that crossing, 138 of 185 buildings now line up to about 2 m. When a fit is weak, it now says so and suggests a wider area to try, instead of drawing something wrong.

### Read a map that's just a picture

Some reports only show a danger zone as a picture, say a landslide area coloured red. A person looks at the legend to see what red means, checks the scale bar, and works out where it is from the streets. The code does the same, then turns the red area into a real shape on the map.

## How it held up

On my own question, the AI now draws the bridge footprint, sorts the nearby properties into full take, partial take and works area, and flags a handful that would lose driveway access. The agency report only says "several properties", so I can't check the count until the design is final. The first try took 168 seconds and drew nothing. The last took about 53.

I won't post a map of my own street, but here is the same kind of answer for a highway project elsewhere in New Zealand:

![Properties a new highway takes around Manakau: whole takes in red, partial takes in amber, with the streams it crosses](/images/dogfooding-ai-house/manakau-highway.jpg)

A few good runs don't prove much, so I built a test set: 40 real-world questions about projects and past disasters, from land taken for a busway to flood plains, landslides and an earthquake. Each one started from a map with only aerial imagery. As a baseline, Claude answered the same question on its own. I switched from ChatGPT to Claude here because I could give it the same kind of tools as our agent: web search, code and public map layers. I compared the answers and maps side by side and graded them myself.

Keep in mind that I built the thing I was grading, many fixes came from problems these same scenarios exposed, and the table shows results after those fixes. Treat the numbers as a rough signal, not a clean benchmark.

| First round, 30 scenarios | Count |
| --- | --- |
| Better than baseline | 6 |
| Equal | 14 |
| Partly there | 9 |
| Weaker | 1 |

A second round of 10 harder questions, written after most of the fixes, is the fairer test, and it went worse: 4 equal, 5 partial, 1 weaker. After fixing what it exposed and rerunning, a few moved up a level, for example from partly there to equal.

![Central Antakya after the 2023 earthquake: city blocks the official damage mapping graded as destroyed, in red](/images/dogfooding-ai-house/antakya-earthquake.jpg)

Most of the better results had an official map layer the AI could find, count from and draw.

The numbers were usually close to the baseline's, so I can't claim our AI is more accurate. The difference is that our answer is drawn on a map you can check.

![Derna, Libya, after the 2023 flood: the flooded area, and buildings classed as destroyed counted per 150 m square](/images/dogfooding-ai-house/derna-flood.jpg)

Derna was graded equal, and both sides gave close numbers. But on this map you can see where the destroyed buildings are and check them against the imagery underneath. A picture in a chat window can look convincing and be a hundred metres off without you noticing. So can a polygon on a map, and some of ours were, but there you can see it.

## What I learned

Most of the gains came from data and tools, not from rewording the prompt. A general AI can search and sketch, but an answer you can check needs real data lined up on one map. That's what a digital twin is: a model of real places and assets with their data attached. With private data, like which pump feeds which zone, I expect the gap to be bigger. And I only found these gaps because I asked a question I actually cared about, the way a customer would. I know the system well, though, so I may still not see it the way a real user does.
