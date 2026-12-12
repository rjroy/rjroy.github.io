---
title: "Fun has no proof that AI can solve"
description: "What my AI game design experiments revealed about the difference between finding a winning route and enjoying the choice."
date: 2026-12-11
draft: true
tags:
  - writing
  - ai-development
  - game-design
---

# AI Can Solve any Problem

In theory, AI can solve any problem. If you give it enough time and context then it can solve any problem. If you define the problem well enough and give it enough guidance to verify its solution then the problem can be solved. It just takes time. The AI generates solutions, verifies the solutions, and presents the solution that is verified to solve the problem.  

I may have laid it on a bit thick, but the point is this only works  if the solution can be verified by the AI. You cannot verify fun through a process the AI understands. It can say "fun is solving a problem" then it defines a problem and verifies it can be solved. You can tell it that "fun is solving a challenging problem" and it can get better at this, but "challenging" to whom? Except this isn't the only part of what makes it fun. This is the same basic argument people have with art and music. 

The basic problem I've found is that AI wants to complete the task as efficiently as possible. This means it generates a solution using the most likely answer. The best fun is not the most likely answer. There is no algorithm for it. There is nothing you can ask the AI to proof there is fun.

I'm not arguing against AI. I'm defining a line. I've made art, music, and fun with AI, but AI did not do that without direct human judgement. AI can solve any problem if you can define the problem well and you have some method of validating the solution. In the case of fun you need to define many small problems to build to the final solution that is fun. Same with art and music.

# Before the Experiment

I built some games with AI. The biggest battle I had with it was defining that the level we were building doesn't need to have a pre-defined solution that makes it winnable. This was most evident in the [*Shattered Worlds*](https://github.com/rjroy/shattered-worlds) game. This game is essentially a survival horror deck builder. Which means its not about winning, its about surviving long enough to escale. Every time we built a new world (there are 15) it took significant back and forth to rebalance it from what the AI had built to make it not "you win!"

# Run the Experiment

I didn't just jump straight to "AI cannot generate fun". I started with research and experiments. There are lots of articles and thoughts about "what makes a game fun." I built a small catalog of this research, and I admit this isn't exhaustive. Then I started to ask it to make a fun game.

The conversation started with the AI asking me what I like in a game. After a little back and forth on that, I let it propose a mechanic. Then let it build the gameplay and the levels. It made a mechanic, and it made a playable game. The problem was it got a lot of little things wrong. I'd equate the game it made to a scrabbled image slide puzzle. So it built something that was fine for 30 seconds, but after that didn't sustained.

*Borrowed Turns* is the game we started with. The AI came up with the idea of stealing and redirecting an enemy's announced attack. It also verified a full-health win in one version of the fight. I saw the puzzle, solved the puzzle, and realized that maybe we could build maybe a dozen of these puzzles but it wasn't really what I'd call fun. It was interesting. But if we tried to build past a dozen of these puzzles they'd just be the repeation. There was also no real risk which ultimiately meant there wasn't actually any choice.

I had fiddled with *Borrowed Turns* game for a couple of nights before I decided it wasn't going to be molded into something fun. Then I just set a `/goal` and told it to make a fun game. When I woke up it built an *Last Light on the Rink*. I had asked for a few minutes experience. So it built a game that was literally a set of timers. The first segment was practice where you skated around the rink. This gives the player a chance to master the controls. Then the second segment has additional skaters enter the ice rink. The player can make a groove in the ice and tell one of the two skaters to follow the groove. The player can also attempt to follow a groove (it was nearly impossible). The third segment has the skaters automatically go to center ice and bow. This a toy and not a game. You cannot lose. But was it fun? I admit there was something there. For the couple of minutes you tried to master it. But then you realize you've seen everything the experience has to offer. It's really not much more interesting than a spinning top. Maybe it can become a game like BeyBlades did for spinning tops. Just not without some human intervention.

# Try Again

I then continued this by given tighter direction and built out [*Barnaby's Order of Last Resort*](https://github.com/rjroy/order-of-last-resort). I iterated with the AI to come to the core concept: the adventures kicked out of other adventuring guilds save the day. The game is made up of heroes, opponents, tactical missions, abilties, adventure perks, and guild upgrades. The AI can help with any one of these and get it 80% there about 50% of the time. But it still doesn't know what fun is. It knows what a solvable mission is, not what a fun mission is.

I had it build tools for determining balance which helped me distrubuted the missions during the roguelite runs. The tool could not tell me if it was fun. Fun for the game I was making came down to "is there more than 1 solution." Or at least that's the rubric I was using. Because in a game about choices (you are a hero because of the choices you make) then making your own choice is the fun. It built quite a lot of missions where the hero had to go from point A to point B and placed them 1 square apart. Or put an enemy on one of the squares you need to defeat then take 1 step. It balanced around 4 turn wins. Most of the problems it was having was around time and space. Maybe these go away as the AI gets better, but I still think we will have one problem.

# Choice is the Point

Let's be reductive, a game is about mastery of choice. Look at many of the most popular games. They are popular because of the choices the players can make. Then look at games that are about skill where they have E-Sports defined around them. They are all about making the right choice in the moment. Sure its reaction time, and agilty, but the real skill in the end is choice. An LLM generates the statisically most likely next answer. It assumes 1 solution. That's not choice. Maybe this is the next path of this journey. How do you define the 1 solution as presenting N solutions?
