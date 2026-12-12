---
title: "Fun has no proof that AI can solve"
description: "An AI can propose a proof and have it checked. What can it check when I ask it to make a game fun?"
date: 2026-12-11
draft: true
tags:
  - writing
  - ai-development
  - game-design
---

The nice thing about asking an LLM for a proof is that I don't have to take its word for it. The model is trained to predict what is statistically likely to come next, and it can write something that looks like a proof without proving anything. A separate checker can reject it if the steps don't follow, and the model can try again. That doesn't mean it'll find a proof. It means I know what would count as one if it did.

I don't have a proof checker for fun. I can tell an AI that fun means solving a challenging problem, but challenging to whom? I can have it check whether a game is winnable, how long it lasts, or whether the player has more than one route. Maybe I can approximate fun that way. But a dull game can pass all those checks, and none of them would tell the model to try again.

I'm not arguing against AI. I've made games, art, and music with it. What's worked for me is breaking the work into smaller problems where I can check the answers. Even when those answers are right, I still have to play the game, look at the art, or listen to the music and decide whether I like what we made.

## What I could check

In [*Shattered Worlds*](https://github.com/rjroy/shattered-worlds), a survival horror deckbuilder, I wanted you to last long enough to escape. The AI kept building worlds around a winning solution, and I kept having to explain that the point was not to lose. As I wrote in [*What Building a Game with AI Taught Me*](/writing/building-a-game-with-ai/), the AI did build me a simulator that could estimate the odds of getting through a world. That told me which worlds needed a closer look, but I still had to play them to see how it felt to barely get out.

I put together a small catalog of writing on what makes games fun and asked the AI to make one. It asked what I liked to play, and we ended up with *Borrowed Turns*, where you can steal an enemy's announced attack and send it somewhere else. The AI verified a full-health win in one version of the fight. To me it felt like one of those sliding puzzles where you put a scrambled picture back together. It was interesting to figure out, but once I saw the trick, there wasn't much risk or much reason to try anything else.

Then I gave it less direction. I set a `/goal` to make something fun to play for a few minutes, and it made *Last Light on the Rink*. You skate around, cut grooves in the ice for other skaters to follow, and try to follow a groove yourself. Then the skaters go to center ice and bow. It lasted a few minutes because it ran on timers. It reminded me of a spinning top: fun to play with for a little while, without anything to win. Once I'd seen what I could do on the ice, that was about it.

For [*Barnaby's Order of Last Resort*](https://github.com/rjroy/order-of-last-resort), we landed on the idea that the adventurers kicked out of other guilds are the ones who save the day. You're a hero because of the choices you make. The AI built balance tools that helped me place missions in a run, but it also made missions where the objective was one square away. Sometimes you had to beat an enemy before you took that step. Those missions were solvable. I wasn't sure there was much to decide.

For that game I kept coming back to whether there was more than one way to solve a mission. That's something I could ask the AI to check. But two routes can amount to the same decision, and counting them doesn't tell me if I have a reason to take one over the other.

What do I ask the AI to prove when the point isn't that I have two ways to win, but that I'd have to think about which one I'd take?
