---
title: "Porting a Llama model on a PlayStation One"
date: "2026-11-30"
description: "A walk through of how I ported the stories260k model to a PlayStation One."
draft: false
---

There is something about running a program on hardware that it was not intended for that draws people in. Perhaps its the challenge of solving problems that might come with ports of such nature, or maybe people just want the bragging rights of doing something that was not supposed to happen. In anycase, there have been numerous successful attempts at carrying out such impossible ports. Some of these include:

1. 
2. 
3. 

There is a plethora of such ports out there.

Fascinated by these attempts, I wanted to try my hand at running a large language model on a playstation one. Partly because I have been fascinated by the computer architecture of the PS One, it has no floating point processing capabilities, it carries out all of its calculations in Fixed point mathematics, which is what gives the playstation one its classic look of wobbly graphics and textures snapping in and out of place and that gives the videos games on this console, and the console itself, a lot of character, this makes it very dear to the homebrew community.

In this article I will go over how I ported the LLM to run on the PSOne, the challenges that I faced and how I solved them.

## Playstation One Architecture

I will not go in to too much detail regarding the PS One architecture because that has already been covered in great detail by other people. I will only give a brief overview of the PS One architecture that concerns the mathematical calculations regarding the implementation of this LLM, and the specs of the console.

The PS One console has a 33 MHz clock, 2 Megabytes of RAM and two coprocessors. The main processor **TODO: add more details here** and the Geometric Transform Engine or the GTE. All the transformations within a videogame, such as rotations and projections are handled by the GTE. 

The Playstation one does not any capability for handling floating point numbers, it can handle them in software, however, it is very slow for our purpose and will take very long for the computations to propagate through the LLM layers. The PSOne does support fixed point mathematics and the GTE is also designed in a way that it operates on fixed point number and is very efficient at it.

In fixed point mathematics, an integer value is chosen to represent the value of 1 and everything else is scaled from there, most commonly, 4096 is chosen as the scale, any number less than 1 is represented between 0 and 4096. The number is represented using a 32 bit variable, where the 32nd bit is a flag that shows the sign of the number, the decimal point can be configured using the rest of the bits, commonly 19 bits are used to represent the number in front of the decimal point, and 12 bits are used to represent the fractional values. 

**TODO: Add a diagram representing the 32 bits**

The fixed point numbers can be added and subtracted like any normal number, however, during multiplication and division the bits must be shifted to avoid overflow.

**TODO: Show fixed point mathematics here**

## The LLM Architecture

The large language model that is implemented here is from Andrej Karpathy's tiny stories series, the Stories260K to be specific. The model has a vocabulary size of 512 and the embedding dimensions are 64. There are 5 identical transformer layers, with 8 KV heads each one of 8 dimensions. Further details regarding the model are given below:

### The Vocabulary and embedding layer

### The Transformer Layers
#### Attention
#### Feedforward Network

### The output

## The PSn00bSDK

## The Port



## References