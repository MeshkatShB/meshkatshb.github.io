---
title: "OpenAI Skydive and the Art of Interrupting an AI Agent"
date: 2026-12-18
permalink: /posts/2026/12/openai-skydive/
excerpt: "What a game of 2048, a Gmail draft, and an Illustrator canvas tell us about building AI agents that can change course while they work."
tags:
  - OpenAI
  - ChatGPT
  - Computer Use
  - Agentic AI
---

Imagine asking an AI agent to tidy up an architecture diagram. It starts aligning the boxes. Halfway through, you realize the uneven spacing was doing useful work. It separated the services your team owns from the ones another team maintains.

How quickly can you say “keep those two groups apart” and see the agent change course? How much work will you have to undo?

That’s the question I’d use to evaluate **Skydive**, a feature in the ChatGPT desktop app for macOS. It can follow what’s happening on your screen, take spoken or typed instructions, and operate your apps while you watch. You can revise the request as the result takes shape.

## What changes between one click and the next?

[CNET’s recap of the launch](https://www.youtube.com/watch?v=gFV1engMDMM) opens with a useful little test. In [2048 at 0:32](https://www.youtube.com/watch?v=gFV1engMDMM&t=32s), the player gives voice commands. Every move changes the board. A direction that made sense a second ago can become a bad choice as soon as a new tile appears.

In the [Gmail demo at 1:13](https://www.youtube.com/watch?v=gFV1engMDMM&t=73s), Skydive drafts and formats an email. Here the thing that changes might be your own judgment. A paragraph can sound fine when you dictate it and look far too long once you see it in the compose window. You can ask for a shorter version right there.

The [Excalidraw sketch at 2:39](https://www.youtube.com/watch?v=gFV1engMDMM&t=159s) and the [Illustrator session at 5:31](https://www.youtube.com/watch?v=gFV1engMDMM&t=331s) take that idea further. On a shared canvas, a phrase like “move that one a little to the left” can save you the trouble of describing an object, its coordinates, and its relationship to everything around it. The hard part for the agent is figuring out which object you meant before it moves anything.

## Why continuous input matters

Two playful examples make the timing problem especially clear. One involves [finding a moment in a video](https://www.youtube.com/watch?v=gFV1engMDMM&t=247s). The other is [rock paper scissors in Photo Booth](https://www.youtube.com/watch?v=gFV1engMDMM&t=296s). A screenshot taken after the moment has passed may contain no evidence of what just happened.

In [OpenAI’s technical overview](https://openai.com/index/meet-skydive/), the model continues receiving screen updates while actions are in progress. Spoken instructions also arrive as a stream. That means a correction can reach the model while it’s still carrying out the previous instruction.

OpenAI reports that on OSWorld 2.1, desktop tasks took about two minutes with Skydive versus eleven minutes with its previous computer-use interface at similar accuracy. That’s a useful measure of speed. For collaborative work, I’d also measure **how many unwanted actions happen after a user starts correcting the agent**.

## A test I’d run on the diagram

I’d give the agent a copy of the diagram and ask it to align all the services. As soon as it moves the first box, I’d tell it to keep the two ownership groups separate. Then I’d check three things.

1. Does it stop moving boxes across the boundary?
2. Does it put the first box back if it already crossed the boundary?
3. Can it finish aligning the services within each group without another explanation?

The second question is easy to overlook. An agent can follow every instruction from that point onward and still leave a misleading diagram behind.

For a Gmail draft, I’d set a different boundary and keep the final send under manual control. OpenAI says Skydive pauses briefly for review before certain actions, including sending a message. Moving the mouse takes control back, and pressing Escape twice ends the session. The [closing section of the video](https://www.youtube.com/watch?v=gFV1engMDMM&t=514s) covers safety, privacy, and availability.

The part I’d most like to see in the next demo is the recovery. Show me the moment someone changes their mind, the edit that’s already gone wrong, and what the agent does with it.
