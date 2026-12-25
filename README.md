# Krishna Tiwari

I'm a developer from Harda, Madhya Pradesh, India. I don't have a laptop, so everything here is written on my phone in Termux and built/signed by GitHub Actions. I install the APKs on the same phone (4 GB RAM) and actually use them, which keeps the feature list honest — if something's in the app, I probably got annoyed by its absence myself.

Most of my projects are Android apps around focus, blocking, and doing things without root. I also write about LLM safety on the side.

## Projects

- **[QuestBlock](https://github.com/krishna000627-pixel/questblock)** — finish real-world quests to earn coins, spend coins to unlock blocked apps. YouTube study gate and Shorts/Reels blocking included. Kotlin, Jetpack Compose, Room.
- **[Focus Brick](https://github.com/krishna000627-pixel/focus-brick)** — a deliberately strict launcher/Pomodoro blocker. Apps are blocked unless allowed, focus sessions can't be paused, and strict mode is behind a PIN.
- **[FlowNode](https://github.com/krishna000627-pixel/FlowNode)** — non-root automation built from small nodes (SMS triggers, notification replies, device actions), in the spirit of Tasker/n8n but for a phone.
- **[SwarKatha](https://github.com/krishna000627-pixel/swarkatha)** — Hindi audiobook player that uses on-device text-to-speech with separate narrator/male/female voices and a read-along transcript.
- **[Aria Reply](https://github.com/krishna000627-pixel/whatsapp-autoresponder)** — auto-replies to WhatsApp notifications using Groq/Gemini, with per-chat context and contact/group filters.
- **[SleepTimer](https://github.com/krishna000627-pixel/sleeptime)** — tiny offline sleep timer: fades audio out, pauses playback, locks the screen. Shake the phone to add five minutes.

## Research

**[Safe in Isolation, Unsafe in Composition](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries)** is a preprint I wrote on how aligned LLMs can refuse a harmful request outright but still comply when the same request is split across multiple agents/tasks. Short version of the result: monolithic prompts were refused 93.3% of the time in my tests; split three ways, they weren't refused at all. It also proposes a defense (splitting the trusted harness from the untrusted orchestrator) and a small evaluation protocol for checking this without using real harmful payloads.

[Read the paper](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries) · [Interactive site](https://llmarchitecturalboundaries.vercel.app) · [PDF](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries/releases/latest/download/Safe_in_Isolation_Unsafe_in_Composition_Preprint.pdf) · [DOI](https://doi.org/10.5281/zenodo.25164032) · [ORCID](https://orcid.org/0009-0005-4562-8883)

## Other stuff

- [Portfolio](https://portfolio-six-cyan-33.vercel.app) — the apps above, presented a bit more nicely
- [LocalLift](https://locallift-psi.vercel.app) — small-business sites I made with a local contact/lead setup
- [wrkd](https://wrkd-one.vercel.app) — a small homework utility, mostly an excuse to ship something web-based quickly
- [App Hub](https://github.com/krishna000627-pixel/apphub) — the little build/sign/install helper behind the phone-only workflow

Stack-wise it's mostly Kotlin + Jetpack Compose and GitHub Actions, with HTML/CSS/JS when something is a website instead of an app, and LaTeX for the paper.
