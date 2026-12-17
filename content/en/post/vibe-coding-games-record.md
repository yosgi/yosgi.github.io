---
title: "Vibe Coding Games Record"
date: 2026-09-24 00:00:00
description: "Werewolf with AI players, a creature roguelike, a real-time Pokémon battler and a walkable Hobbit village, and the problem in each that took the most thought."
categories:
  - Projects
tags:
  - Game Development
  - AI
  - Godot
  - Three.js
draft: false
translationKey: four-small-games
aliases:
  - /post/i-made-a-small-3d-game-with-ai/
  - /post/how-to-play-evo-partner-expedition/
  - /post/pokemon-rumblefield/
  - /post/how-to-play-werewolf-ai/
---

I make small games after work, usually about something I already love. AI writes a lot of the code now, so getting a game to run is no longer the slow part. What takes the time is everything around it: what happens when something fails, what the hosting will accept, and whether it feels right.

Here are four of them, each with the problem that took the most thought. They all run in a browser, so you can open any of them from the link.

## Werewolf AI {#werewolf-ai}

[Play it here.](https://werewolf-ai-etn.pages.dev/)

I love Werewolf, but it needs eight or more people, and that's hard to arrange once everyone works. So you can create a room, share the code with friends, and let AI players fill the empty seats.

![Creating a Werewolf AI room](/images/games/werewolf-ai/create-room.png)

Getting AI players into the seats was only the start. The harder part was keeping the game working around them.

The server decides what each seat sees, so you only ever see your own role and your own night results.

A model call can fail, time out or run out of budget. When that happens, a rule-based strategy takes that turn, and the message is labelled as a rule template rather than passed off as the model. The game never stalls waiting for a model.

There used to be a hosted model. Now the host brings their own OpenAI-compatible key. The server deletes it when the game ends, the host leaves, or the room sits idle for 24 hours. A custom endpoint has to be a public HTTPS address, with no localhost, IP addresses or redirects, and each room has a call budget.

The model provider still receives the AI players' roles and the game context, and the host could read them in their own logs. So the game says plainly that it's for fun, not fair competition.

## Evo! Partner Expedition {#evo-partner-expedition}

[Play it here.](https://evo-expedition.pages.dev/)

I love collecting creatures and watching them evolve, so I tried putting that into a roguelike card auto-battler. Before each fight the shop offers a few partner cards, and you decide who to recruit, whether to reroll, and who stands in the front row. Three matching cards combine into an evolution. Then the team fights on its own and you find out whether your choices worked.

![Evo! Partner Expedition](/images/projects/evo-boss-en.png)

It's built in Godot, and the hard part turned out to be hosting it. The web build is a 40 MB engine file plus 52 MB of game data, and Cloudflare Pages, where it's hosted, won't serve a file over 25 MB. So the build splits both files into parts, and a small script in the page wraps the browser's `fetch`. When the game asks for one of those files, the script fetches the parts in order and hands back one continuous download with the original size. The loading bar still works, and the game never knows the files were split.

## Pokémon Rumblefield {#pokemon-rumblefield}

[Play it here.](https://creature-arena.pages.dev/)

After Evo I wanted a battle you play while it happens. Your Pokémon move and attack on their own. You watch, and spend the Poké Balls you earn on swaps, shields, evolution and help from a partner. Ultimates charge separately and unlock at the final form. You can play solo, duel a friend or team up through an invite link. It's also Godot, so it uses the same loading trick.

![Pokémon Rumblefield](/images/projects/pokemon-rumblefield-showcase.png)

The hard part is balance. I want every choice to cost something: shield a wounded partner or swap in the next one, evolve now or save the Poké Balls for a better moment. If one option is always right, there's no decision left. I'm still tuning it.

## Our Little Shire {#our-little-shire}

[Play it here.](https://shire.siqi-liu.com/)

This one started with a photo that matters to me: a little Hobbit house with a red door, a stone path and flowers. I wanted to turn it into a place you could walk through. I used the photo as a reference, adjusted the village in Blender, generated some characters with Meshy and put it all in the browser with Three.js. Then I added small things to do: clean an old ring, solve a nine-tile puzzle, feed the animals, play fetch with a dog.

![Walking through the village in Our Little Shire](/images/projects/our-little-shire-exploring.jpg)

The hard part was feel. The first version ran quickly. Then the dog jittered up and down crossing a wooden board, carried the ball at its neck after fetching it, and the girl swayed side to side like a robot. The code could be inspected and changed, but nothing in it said the dog looked wrong. I only found these by walking through the game myself, and most of them took several tries.

## What they have in common

None of these is a big game. Each one still made me deal with something a quick demo skips, and that's the part I enjoyed most.
