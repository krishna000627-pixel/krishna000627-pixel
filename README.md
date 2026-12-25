<div align="center">

<!-- Header Banner (capsule-render) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,50:1A1B27,100:24283B&height=210&section=header&text=Krishna%20Tiwari&fontSize=56&fontColor=C0CAF5&fontAlignY=38&desc=Android%20Builder%20%E2%80%A2%20Independent%20AI%20Safety%20Researcher%20%E2%80%A2%20Harda%2C%20MP%2C%20India&descSize=17&descColor=7AA2F7&descAlignY=62&animation=fadeIn" width="100%" alt="Krishna Tiwari header banner" />

<!-- Typing animation (readme-typing-svg) -->
<a href="https://github.com/krishna000627-pixel">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=7AA2F7&center=true&vCenter=true&multiline=false&width=680&height=42&lines=No+laptop+%E2%80%94+building+%26+shipping+Android+apps+from+a+phone;Kotlin+%E2%80%A2+Jetpack+Compose+%E2%80%A2+Material+3+%E2%80%A2+GitHub+Actions;Non-root+automation%2C+focus+systems+%26+offline-first+tools;Exploring+compositional+AI+safety+%26+multi-agent+alignment" alt="Typing animation" />
</a>

<br />

<!-- Quick links -->
<a href="https://portfolio-six-cyan-33.vercel.app">
  <img src="https://img.shields.io/badge/Portfolio-1A1B27?style=for-the-badge&logo=vercel&logoColor=7AA2F7" alt="Portfolio" />
</a>
<a href="https://llmarchitecturalboundaries.vercel.app">
  <img src="https://img.shields.io/badge/Research_Site-1A1B27?style=for-the-badge&logo=readthedocs&logoColor=BB9AF7" alt="Research Site" />
</a>
<a href="https://orcid.org/0009-0005-4562-8883">
  <img src="https://img.shields.io/badge/ORCID-0009--0005--4562--8883-1A1B27?style=for-the-badge&logo=orcid&logoColor=A6CE39" alt="ORCID" />
</a>
<a href="https://doi.org/10.5281/zenodo.25164032">
  <img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25164032-1A1B27?style=for-the-badge&logo=zenodo&logoColor=7DCFFF" alt="DOI" />
</a>
<img src="https://komarev.com/ghpvc/?username=krishna000627-pixel&style=for-the-badge&color=7AA2F7&labelColor=1A1B27&label=VIEWS" alt="Profile views" />

</div>

---

I'm a developer from Harda, Madhya Pradesh, India. I don't have a laptop, so everything below was written on a phone in Termux and built/signed by GitHub Actions. I install the APKs on that same phone (4 GB RAM) and use them daily — which keeps the feature lists honest. If a feature is mentioned here, I probably got annoyed by its absence and added it myself.

Most of what I build is Android apps around focus, blocking and local-first tools, all without root. I also write about LLM safety.

## 📱 Main projects

### [QuestBlock](https://github.com/krishna000627-pixel/questblock) · [latest release](https://github.com/krishna000627-pixel/questblock/releases/latest)

Screen time you earn. Finish real-world quests to earn XP and coins, then spend coins to unlock the apps you blocked.

- Six quest types (daily, weekly, one-time, multi-day challenges, step-by-step routines, timed focus) with XP, coins, ranks, streaks and badges.
- Blocker for apps, websites and Shorts/Reels via an accessibility overlay: per-app coin pricing, daily limits and lock schedules. Rules can't be loosened until midnight, and Strict mode bounces you out of QuestBlock's own settings pages.
- A YouTube gate that tries to tell study videos from fun ones — study is free, entertainment costs coins, and unfinished chapters get a study-first prompt.
- School stuff I built for myself: homework tracker, attendance (school + coaching), chapter tracking and marks for MT 1 through MT 3.
- 30+ themes, a mode that turns the whole app into a working Termux-style terminal, and an optional built-in minimal launcher (SmarterPhone) with a music/audiobook player (Walkman).

Kotlin, Jetpack Compose, Hilt, Room. About 176 Kotlin files; my own README in the repo goes into considerably more detail than it should.

### [Focus Brick](https://github.com/krishna000627-pixel/focus-brick) · [latest release](https://github.com/krishna000627-pixel/focus-brick/releases/latest)

The stricter, simpler sibling of QuestBlock: a dumb-phone launcher for people who keep unlocking their own blocker apps.

- Default-deny: only apps you mark **Allowed** open from the home screen. Dialer, keyboard, system UI and permission screens are always allowed, so you can't lock yourself out of the phone itself.
- Pomodoro focus sessions where there is no pause and no paid unlock — you finish the session or you don't use the app.
- Outside a session, blocked apps can be borrowed for 10 minutes by spending coins earned from habits, to-dos and finished sessions.
- Strict mode, the settings window (2 minutes) and emergency exit (5 minutes) are all behind a PIN. An optional permission lets the blocker switch its own accessibility service back on if something turns it off.

Kotlin, Jetpack Compose, Room, DataStore. Personal/hobby project — deliberately not trying to be Play Store policy-friendly.

### [FlowNode](https://github.com/krishna000627-pixel/FlowNode) · [latest release](https://github.com/krishna000627-pixel/FlowNode/releases/latest)

Workflow automation for a phone, built from small nodes like n8n/Tasker, but with no root, no ADB and no Shizuku.

- 110 nodes across 7 categories: triggers, logic, data/files/crypto, messaging & AI, device control, UI/accessibility, and web/n8n integrations.
- An incoming SMS can find-my-phone alarm the device, turn the torch on, or text back the battery level and GPS location.
- WhatsApp notifications can be answered directly with an AI node, using `RemoteInput` — the other app never has to open.
- A reliability hub that checks all 17 special permissions these nodes need (notification access, accessibility, overlay, exact alarms…) and links straight to the right Android settings page when one is missing. Most "my automation stopped working" problems are one of those toggles.

Kotlin, Jetpack Compose.

### [SwarKatha](https://github.com/krishna000627-pixel/swarkatha) · [latest release](https://github.com/krishna000627-pixel/swarkatha/releases/latest)

Hindi audiobook player for Divya Amar Academy, narrated entirely on-device with Android's built-in text-to-speech.

- Chapters are `ch_XXX.json` packs where each line is tagged Narrator, Male or Female — each voice has its own picker, speed and pitch.
- Read-along transcript that follows the narration; tap a line to jump to it.
- Looping background music per mood (calm / tense / battle) plus sound-effect cues, all from local files.
- Import a pack once and it stays in app storage. The manifest doesn't even declare an internet permission, and it runs fine on my 4 GB phone because the voices are the phone's offline TTS, not streamed audio.

Kotlin, Jetpack Compose.

### [Aria Reply](https://github.com/krishna000627-pixel/whatsapp-autoresponder) · [latest release](https://github.com/krishna000627-pixel/whatsapp-autoresponder/releases/latest)

Auto-replies to WhatsApp notifications with AI, without opening WhatsApp.

- Pipeline per notification: dedupe → resolve the sender → contact/group filters → merge bursts into one reply → per-chat context → Groq or Gemini → reply delivered through `RemoteInput`.
- Groq (default model `openai/gpt-oss-120b`) or Gemini (`gemini-2.5-flash`), selectable in the app; API keys are stored encrypted on the device.
- A test-notification button runs the whole pipeline on a fake notification, so you can check it before trusting it with real chats.
- Fair warning, written in its README too: message text goes to whichever AI provider you configure. Filter out any chat you don't want that to happen to.

Kotlin. Built and released from Termux with the same setup/release scripts as QuestBlock.

## 🔬 Research

**[Safe in Isolation, Unsafe in Composition](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries)** is a preprint I wrote on a hole in how LLMs are safety-tested: a harmful request refused outright will often be complied with when the same task is split across several agents, because each piece looks harmless on its own. In my tests, monolithic prompts were refused 93.3% of the time; split three ways across agents, they were refused 0.0% of the time. The paper formalises that decomposition, proposes splitting a trusted harness from an untrusted orchestrator as a defense, and includes a small Python evaluation harness (`eval/`) that runs a dry-run depth sweep with no API keys.

[Paper repo](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries) · [Interactive site](https://llmarchitecturalboundaries.vercel.app) · [PDF](https://github.com/krishna000627-pixel/LLMarchitecturalboundaries/releases/latest/download/Safe_in_Isolation_Unsafe_in_Composition_Preprint.pdf) · [DOI](https://doi.org/10.5281/zenodo.25164032) · [ORCID](https://orcid.org/0009-0005-4562-8883)

## 🌐 Smaller things

- **[SleepTimer](https://github.com/krishna000627-pixel/sleeptime)** — offline sleep timer: fades audio out, pauses playback, optionally locks the screen, shake the phone to add five minutes. No accounts, ads, trackers or network.
- **[App Hub](https://github.com/krishna000627-pixel/apphub)** — the Android app that manages the phone-only build loop behind most of the above: build history, error cards, Termux release scripts.
- **[Portfolio](https://portfolio-six-cyan-33.vercel.app)** · **[LocalLift](https://locallift-psi.vercel.app)** · **[wrkd](https://wrkd-one.vercel.app)** — the web side: this portfolio, small-business sites with a lead setup, and a small homework utility.

## 🛠️ Tech stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,java,ts,js,html,css,git,githubactions,vercel&theme=dark" alt="Tech stack icons" />
</div>

Stack-wise: Kotlin + Jetpack Compose and GitHub Actions for the apps, HTML/CSS/JS when something is a website instead of an app, and LaTeX plus a bit of Python for the paper.

## 📊 GitHub stats

<div align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=krishna000627-pixel&show_icons=true&theme=tokyonight&hide_border=true&bg_color=1A1B27&title_color=7AA2F7&icon_color=BB9AF7&text_color=C0CAF5" alt="GitHub stats" />
  &nbsp;
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=krishna000627-pixel&layout=compact&theme=tokyonight&hide_border=true&bg_color=1A1B27&title_color=7AA2F7&text_color=C0CAF5&langs_count=8" alt="Top languages" />
  <br /><br />
  <img src="https://streak-stats.demolab.com?user=krishna000627-pixel&theme=tokyonight&hide_border=true&background=1A1B27&ring=7AA2F7&fire=F97316&currStreakLabel=BB9AF7&sideLabels=C0CAF5&currStreakNum=C0CAF5&sideNums=C0CAF5&dates=7DCFFF" alt="GitHub streak stats" />
</div>

## 📌 Featured repos

<div align="center">
  <a href="https://github.com/krishna000627-pixel/questblock">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=krishna000627-pixel&repo=questblock&theme=tokyonight&hide_border=true&bg_color=1A1B27&title_color=7AA2F7&text_color=C0CAF5&icon_color=BB9AF7" alt="QuestBlock repo card" />
  </a>
  &nbsp;
  <a href="https://github.com/krishna000627-pixel/LLMarchitecturalboundaries">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=krishna000627-pixel&repo=LLMarchitecturalboundaries&theme=tokyonight&hide_border=true&bg_color=1A1B27&title_color=7AA2F7&text_color=C0CAF5&icon_color=BB9AF7" alt="Research repo card" />
  </a>
</div>

## 📈 Activity

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=krishna000627-pixel&theme=tokyonight" alt="Profile activity summary" />
</div>

## 💬 Random quote

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random quote" />
</div>

## 🐍 Contribution snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/krishna000627-pixel/krishna000627-pixel/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/krishna000627-pixel/krishna000627-pixel/output/github-contribution-grid-snake.svg" />
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/krishna000627-pixel/krishna000627-pixel/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

---

<div align="center">
  <sub>Built on a phone. Shipped via GitHub Actions. Always experimenting.</sub>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24283B,50:1A1B27,100:0B1020&height=110&section=footer" width="100%" alt="Footer wave" />
</div>
