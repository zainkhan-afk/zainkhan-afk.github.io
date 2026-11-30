---
title: "Porting a Llama model on a PlayStation One"
date: "2026-11-30"
description: "A walk through of how I ported the stories260k model to a PlayStation One."
draft: true
---

There is something about running a program on hardware that it was not intended for that draws people in. Perhaps its the challenge of solving problems that might come with ports of such nature, or maybe people just want the bragging rights of doing something that was not supposed to happen. In anycase, there have been numerous successful attempts at carrying out such impossible ports. Some of these include:

1. 
2. 
3. 

There is a plethora of such ports out there.

Fascinated by these attempts, I wanted to try my hand at running a large language model on a playstation one. Partly because I have been fascinated by the computer architecture of the PS One, it has no floating point processing capabilities, it carries out all of its calculations in Fixed point mathematics, which is what gives the playstation one its classic look of wobbly graphics and textures snapping in and out of place and that gives the videos games on this console, and the console itself, a lot of character, this makes it very dear to the homebrew community.

In this article I will go over how I ported the LLM to run on the PSOne, the challenges that I faced and how I solved them.

## Playstation One Architecture

I will not go in too much detail regarding the PS One architecture because that has already been covered in great detail by other people. I will only give a brief overview of the PS One architecture that concerns the mathematical calculations, and the specs of the console.

The PS One console has a 33 MHz clock, 2 Megabytes of RAM and two coprocessors. 

## References