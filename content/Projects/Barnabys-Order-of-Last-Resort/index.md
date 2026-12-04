---
title: Barnaby's Order of Last Resort
description: An illustrated tactics game about choosing a company, trusting its standing orders, and knowing when to intervene.
date: 2026-12-03
status: active
cover: /Projects/Barnabys-Order-of-Last-Resort/order-of-last-resort-cover.webp
tags:
  - game
  - tactics
  - godot
  - ai
---

In *Barnaby's Order of Last Resort*, you found a guild, hire three adventurers, and take jobs the company might not be entirely suited for. The Anxious Knight guards. The Enthusiastic Caster fires at the nearest target, which isn't necessarily an enemy. The Friendly Crypter can summon a skeleton that gets in everybody's way.

These aren't problems you solve by levelling up until the quirks go away. They're reasons to think about who goes first, where everyone stands, and which hero gets your attention this round.

**Play:** [Barnaby's Order of Last Resort](https://rjroy.github.io/order-of-last-resort/) | **Source:** [GitHub](https://github.com/rjroy/order-of-last-resort)

## One command a round

Each hero has a standing order. Each round you can override one of those orders with a move or an ability. The other heroes carry on. That makes a direct command an exchange: moving the Knight out of the Caster's way might give you a clear shot, but it also means giving up Guard for that round.

The Forecast shows how the round would play out in order. You can draft a command, see what changes, and take it back. Nothing moves until you commit. An early version could predict that one hero would push an enemy out of a square, then refuse to let a later hero move into it. The forecast looked ahead, but target selection was still looking at the start of the round. We made the two use the same projected board. If the only way to learn what your company will do is to watch it go wrong, trusting them isn't much of a choice.

[![Founders’ Drill with Pip still on F3, a projected move to F2, and the round forecast open.](/Projects/Barnabys-Order-of-Last-Resort/screenshots/practice-forecast.webp)](/Projects/Barnabys-Order-of-Last-Resort/screenshots/practice-forecast.webp)

*In practice, Pip's drafted move replaces Blast Nearest for one round. Edwin still guards, and Marta still heals.*

## From a bridge to a guild

The [first playable experiment](https://github.com/rjroy/order-of-last-resort/blob/9981eed589525816a4f5190c1eafde9d2386c443/.lore/work/games/company-of-unlikely-heroes/experiments/001-ferryman/record.md) was a ferryman rescue on a small bridge. The assistant proposed the rescue and the comparison between direct control and standing orders. I specified the heroes' abilities, their targeting quirks, and the rule that lets you interrupt one order while the others stand. It was a collaborative design, not an AI independently inventing the game.

That first comparison exposed a mistake. The standing-orders-only version couldn't win from the same opening. The Caster could hold or blast, but neither order let him pull the ferryman toward safety. We added a rescue order so both modes had a way to succeed. Until then, a player preferring the hybrid mode would have told us more about a missing ability than about how much control they wanted.

The rescue grew into fixed outings, first pairing a fight with an escort, then bringing the same company into encounters with different jobs. [Commissions](https://github.com/rjroy/order-of-last-resort/blob/9981eed589525816a4f5190c1eafde9d2386c443/.lore/work/games/company-of-unlikely-heroes/experiments/006-commission-routes/record.md) replaced those fixed routes. Now you know where you're going and recruit before seeing the route. Each field report describes the immediate mission and hints at what might follow. A clue can matter before you see the next fork, because you may have to choose an upgrade first.

Wounds, orders, and temporary upgrades carry through the commission. Returning clears the temporary upgrades; guild pay goes toward permanent options such as new recruits and standing orders. Later, *The Dragon Who Retired* added a four-chapter story alongside ordinary commissions. Its first job sounds like a dragon fight. The dragon has already agreed to leave. Your job is to keep the slayers from breaking his door.

[![Commission board showing An Unreasonable Eviction, Hold the Line, and The Bridge Is Out.](/Projects/Barnabys-Order-of-Last-Resort/screenshots/commission-board.webp)](/Projects/Barnabys-Order-of-Last-Resort/screenshots/commission-board.webp)

*A new guild can take the dragon's first chapter or choose either of the other two jobs.*

## The board became a book

The prototype drew its figures in Godot. The ferryman crossing became an art pilot, and the illustrated book went from an alternate battle presentation to the only one. It now carries the guild scenes as well as battles: you take the commission, read the reports, and plan the next round in the same book.

The figures look like pieces on a tabletop. They're built and animated in Blender, then rendered into sprite sheets for the game. I liked the painted crossing, but I wanted to see every tile before selecting one. We kept the painting and drew a quiet grid underneath the figures, so the board could still read as a place without making the player guess where a piece stood.

The project started in Mind Garage as *The Company of Unlikely Heroes*. It moved into its own repository with its experiment records and art sources intact. The old name still appears in the source paths.

## What the experiments can tell me

The records distinguish between a route that works and a route someone wants to take again. Tests can show that the ferryman can be rescued, that a forecast matches the committed round, or that a scout's clue points to a real option at the next fork. They can't tell me whether I enjoyed giving up control or kept intervening because I didn't trust the orders. Wanting another run and actually starting one are different evidence, too.

There is a playable game now, with a browser build and a campaign that grew out of those small tests. The question from the bridge is still the one I care about: when I spend my one command, am I doing something only this company could make possible, or am I just keeping it out of trouble?
