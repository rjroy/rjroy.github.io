---
title: "Fun has no proof that AI can solve"
description: "What my AI game design experiments revealed about the difference between finding a winning route and enjoying the choice."
date: 2026-12-11
tags:
  - writing
  - ai-development
  - game-design
---

These are notes for an article, not the article yet.

I've run a lot of experiments to see if AI can develop a game that's fun. The Thoughtloom report picked up a few of them. It isn't the whole story. I used AI to shape ideas and build *Barnaby's Order of Last Resort*. It helped me make a game. I still don't think it knows what fun is.

The fundamental problem, as I see it, is that an LLM is built to give an expected response. Fun isn't what's expected or what's common. I don't mean that fun has to surprise me every time. I mean that giving me the answer most people would recognize as fun isn't the same as making something I have fun playing.

I don't think this is about whether the next model will be better at interpreting what I mean by fun. Fun doesn't have an interpretation. It just is. I play the game and either I have fun or I don't. Someone else can play the same game and feel differently.

What the AI can answer: Does this mission actually have a choice? How are these two heroes different, really? Those are useful questions. If the same plan works with either hero, that's something I can look at. But returning the greatest common denominator gets you route calculus. It can tell me which routes work. It can't tell me if I enjoy deciding which one to take. That's not a balance problem.

*Borrowed Turns* is one example to come back to. The AI came up with the idea of stealing and redirecting an enemy's announced attack. It also verified a full-health win in one version of the fight. When I played it, it felt impossible to lose, and I wasn't sure the choices were interesting. Coming up with the mechanic and knowing whether it was fun to play were two different things.

Still to add: more of the experiments the report didn't cover, and a concrete example from *Barnaby* of what the AI could tell me about a mission versus what I learned by playing it.

## Experiment notes from the Thoughtloom report

### Borrowed Turns

- The AI proposed stealing and redirecting an enemy's announced attack. I picked that hook and shaped the brief. The early variants mostly changed the restrictions on Capture, not what I could do with it. I pointed out the difference.
- In a later fight the AI verified a full-health win. Playing it, I felt like I couldn't lose, and I wasn't sure the choices were interesting.
- My next revision changed three things together: arm Capture before using it, take a hit to acquire the attack, and lose access to it when the enemy it came from dies. My note afterward: “That felt good. It was engaging, but not really repeatable. Which I think is fine.” I didn't test which of those three changes made the difference. I also didn't test whether anyone else would choose to play again.
- In six later Capture/Shine trials, every opponent had a verified winning route. Anchor and Puller had different effects, but the same short sequence worked against both. That doesn't make the opponents equivalent. It gives me a better question: what situation would actually make me change my plan? There's no recorded human play for those six trials.

### Barnaby's Order of Last Resort

- In the bridge rescue, direct control had an advantage because the standing orders couldn't rescue anyone. Adding a rescue action gave the player a reason to consider delegation. Using the same projected board for Forecast and targeting meant the player could act on what the forecast showed.
- Now delegation works. That still leaves the design question: does spending my one override feel like a clever use of this company, or am I just correcting its mistakes? These details came from Thoughtloom's summary of the project write-up, not from a playtest record. I need my own play example here.

### Shattered Worlds

- The AI kept trying to make the game winnable. I was trying to make a game about surviving without losing. Those aren't the same goal.
- The AI built a card-counting simulation that helped me see which worlds had poor odds. That was useful. It couldn't tell me what kind of pressure made a world worth playing. I made the final tweaks after playing repeatedly.
- Source: [What Building a Game with AI Taught Me](../Building-A-Game-With-AI/index.md).

### A test I haven't run

Take one short Barnaby mission. Have the AI find a pair of heroes that look interchangeable, or an override that seems obvious to spend. Have it suggest one rule change and predict what decision will change. Let players try both versions. Record what they chose, what else they considered, whether they enjoyed the choice, and whether they chose to go again. Those are different questions. Keep track of who noticed the problem and who supplied the fix.
