---
title: "OpenAI Skydive and the Art of Interrupting an AI Agent"
date: 2026-12-18
permalink: /posts/2026/12/openai-skydive/
excerpt: "While Skydive searches a video for a man in sunglasses, the presenter keeps talking. How does a desktop agent know when to ignore him and when to change course?"
tags:
  - OpenAI
  - ChatGPT
  - Computer Use
  - Agentic AI
---

Four minutes into [CNET’s recap of the OpenAI Skydive launch](https://www.youtube.com/watch?v=gFV1engMDMM&t=247s), a presenter asks Skydive to open a DevDay recording and find a close-up of a man onstage wearing sunglasses. Skydive scrubs through the video and misses him on the first try. The presenter keeps talking, explaining to the audience what the agent is doing. Then he tells it when to pause.

Somewhere in that stretch of speech, the audience changes. One sentence is for the people watching the demo. The next is for the software.

That’s the part of **Skydive** I find most interesting. It lets you operate your Mac by speaking or typing in the ChatGPT desktop app. While it works, you can explain what it’s doing to a colleague, change your mind, or take over. The agent has to work out which of those things just happened.

## Who’s playing 2048?

The [opening demo](https://www.youtube.com/watch?v=gFV1engMDMM) starts with a quick microphone check. The presenter asks Skydive to turn its on-screen reply red, enlarge it, then clear it. A few seconds later, he opens [2048](https://www.youtube.com/watch?v=gFV1engMDMM&t=32s) and calls out a rapid sequence of moves.

At [0:55](https://www.youtube.com/watch?v=gFV1engMDMM&t=55s), he hands the game over to Skydive. Then he asks it to speed up. And again. And again.

The controls of the game never change. What changes is who chooses the next move. At first, a good agent follows the player’s directions exactly, even if it sees a better move. Once the player hands over the game, waiting for another direction would be a mistake.

## When the conversation becomes input

In [Excalidraw](https://www.youtube.com/watch?v=gFV1engMDMM&t=159s), the team asks Skydive to illustrate their conversation as they explain how it works. Now the running commentary matters. Skydive has to use the explanation as material for the drawing while listening for the instruction to stop.

The presenters describe how the model receives microphone audio and a stream of desktop video while it reasons and takes actions. The client, network, and model all contribute to the delay between a spoken correction and a visible change. A slow component anywhere along that path can leave the agent working with an outdated view of the screen.

The [Photo Booth demo](https://www.youtube.com/watch?v=gFV1engMDMM&t=296s) gives that delay a concrete cost. Luke and Ryan ask Skydive to label the players, keep score, and take a photo without a countdown if Luke wins a round of rock paper scissors. An agent could identify the winner correctly and still take a useless photo a second too late.

## A clock with two kinds of marks

In [Adobe Illustrator](https://www.youtube.com/watch?v=gFV1engMDMM&t=331s), Luke asks for a square document and a clock like one you might see in a classroom. He adds numbers and hands through spoken instructions, then asks Skydive to set the clock to the current time.

The interesting turn comes when he asks how to give it the look of a Swiss railway clock. Skydive sketches ideas over the screen. Luke asks it to apply those ideas in Illustrator and check them off as it goes. Later, he asks for minute marks, more refined hands, and finally a moving second hand controlled through Illustrator’s own tools.

There are two kinds of marks on that screen. Some belong to the conversation and can disappear when the session ends. Others belong to the artwork and should survive a save and reload. If I were testing this agent, I’d reopen the file with Skydive turned off. Are the minute marks still there? Can I select and edit the hands?

## Where the agent should wait

The [Gmail sequence](https://www.youtube.com/watch?v=gFV1engMDMM&t=73s) starts with a draft to Andrew and quickly gets out of hand. The presenters ask for a haiku about Skydive, underlining on every occurrence of the product name, oversized Comic Sans, and a different font and size for each paragraph. They even specify the Oxford comma in the signature.

Then comes the shortest instruction of the whole exercise. Send it. At [2:31](https://www.youtube.com/watch?v=gFV1engMDMM&t=151s), Skydive waits for confirmation before the email goes out.

In the [closing discussion](https://www.youtube.com/watch?v=gFV1engMDMM&t=514s), the safety team explains why that pause matters. A turn-based assistant has a natural break after each exchange. With speech, video, and actions happening continuously, the system has to decide where to put those breaks back in.

OpenAI says it doesn’t retain the live screen video or microphone audio or use those feeds for training. Its [launch notes](https://openai.com/index/meet-skydive/) add an important qualification. If a safety check flags a concern, OpenAI may keep a transcript, a text summary of the screen, and a record of the actions taken.

At launch, Skydive was available on macOS to Business Premium users worldwide and Pro users outside the EEA, the UK, and Switzerland. Default speed was available to all eligible users, with Fastest available to Pro 500 users. OpenAI said Windows support and wider Pro availability were in progress.

The two moments I’d put side by side are the photograph and the email. Waiting a second can ruin the photograph. That same second can give someone a chance to catch the wrong Andrew in the recipient field. For a real-time agent, knowing when to wait is as much a part of the task as knowing where to click.
