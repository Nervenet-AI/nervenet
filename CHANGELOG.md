# Changelog

All notable changes to Nervenet are listed here, newest first. Version numbers follow
[Semantic Versioning](https://semver.org/). Dates are written as YYYY-MM-DD.

## [1.0.8] - 2026-12-04

Use Google's models on your Antigravity plan: add the Google Antigravity provider, sign in with Google and pick a model.

- **Google Antigravity (your plan) is a provider now.** Providers › Add provider › Google Antigravity. Nervenet gets
  Antigravity from Google for you (checked against Google's own checksum), you sign in with your Google account, and
  your plan's models appear in the model menus like any other model. Chats on them count toward your Antigravity plan;
  Nervenet charges nothing.
- **You sign in with Google, and Nervenet never sees the sign-in.** "Sign in with Google" opens Google's own sign-in
  page. The sign-in stays with Antigravity on your computer.
- **How it works, and why.** Since the start of December Google lets other apps use an Antigravity plan, but only with
  Antigravity's own agent doing the work. Using the sign-in directly as a model is still forbidden, and breaking that
  can get an account's Antigravity access suspended. So in a chat on one of these models that agent does the work
  inside Nervenet's window, under Nervenet's name and with your custom instructions.
- **Nervenet's tools.** Nervenet hands that agent its own tools (files, commands, the browser, your connectors), with
  the usual cards and approvals. Some accounts don't accept tools from other apps (an organisation can switch that off
  for its people). There the agent works with its own tools: without asking it may change files in the chat's folder
  and run commands that only read, and for everything else you switch the chat to Allow All and Bypass.
- **From other chats too.** Optional and off by default: a chat on another model can hand a task to Google's agent and
  get its report back. In Manual mode you approve each one.

Good to know: such a chat has no compaction (the agent keeps its own context), Auto mode asks you as Manual does, and
Settings › Privacy can't hide details from it. What you write goes to Google under Antigravity's terms.

Your chats, settings and keys are not changed by this update.

Tested with the real Antigravity on one Windows computer: the sign-in status, the model list and real chats (an edit,
a command, a follow-up). Not tested yet: Nervenet's own tools with the real Antigravity (the test account doesn't
accept tools from other apps, so that part was only checked against a stand-in), the automatic install, the sign-in
window on a fresh computer, and macOS and Linux computers. If something doesn't work, please use Report a problem.

## [1.0.7] - 2026-11-27

The agent waits less between its steps, and the browser no longer stalls when Nervenet's window is out of sight.

- **Less waiting between steps.** After every step, Nervenet spent a fifth of a second or more getting ready before
  the next tool could start, and more at the start of every message. That is now a few hundredths of a second. In a
  test with a stand-in model that answers at once, eight quick steps (reading, searching, writing and editing files,
  one command) took 2.2 seconds instead of 4.2. With a real model, most of the wait is the model itself.
- **The browser doesn't stall when Nervenet is minimized or covered.** While Nervenet's window was minimized or behind
  other windows, every browser step could wait 15 seconds for the small picture of the page shown in the chat, and a
  screenshot up to 30. The picture now waits at most a second and a half (and is skipped while the window can't be
  seen), and a screenshot is taken another way after 4 seconds.
- **Downloads in the browser** are reported with the step that started them, also when they take a moment to finish.
- **Two commands started together in Restricted mode** (a background command and another one, for example) no longer
  fail with "The command was not run".

How long the model takes depends mostly on how much it reads each time: the whole conversation so far, plus a
description of every tool and connector action that is turned on. For quicker replies, start a new chat for a new
task, turn off connector actions you don't use, use a smaller context window (Settings › Providers) so long chats are
summarized sooner, and use a lower reasoning effort for routine work.

Your chats, settings and keys are not changed by this update.

Not tested yet: the browser while Nervenet's window is minimized or covered (the automated checks can't show a window
on screen), and macOS and Linux computers.

## [1.0.6] - 2026-11-24

The agent does what you ask, the way you ask, and works with the files you give it.

- **The agent follows your decisions.** When you ask for something, it does it your way: "post 50 comments" means
  50, not a handful. If it sees a real risk you may not know about, it says so once, in a sentence, and then does it.
  It no longer argues, repeats a warning you already heard, or adds limits of its own (doing only some of the items,
  a slower pace, waiting between steps). Asking for a set of steps is your go-ahead for all of them. If it truly can't
  do part of a task, it says so once and does the rest.
- **Goals keep your conditions.** A goal holds what you asked for and the limits you set, not stricter ones of the
  agent's own, and while there is work left that it can do now, the agent keeps going instead of spacing it out.
- **Files you attach stay with the chat.** Every file or picture you attach to a message (picked, dropped, pasted, or
  sent from another device with remote access) is now copied into the chat's own folder. The agent can open, change
  and work on the file itself, not only read its text, even when the chat can't reach the folder where you keep the
  original. It changes your original only when you ask for that. Clicking an attached file opens the chat's copy, and
  a branch of the chat keeps the file after you move or delete the original. Files over 500 MB aren't copied. The
  copies take disk space until you delete the chat, and are deleted with it.

Your chats, settings and keys are not changed by this update. Files attached before it stay where they were.

Not tested yet: how closely each model follows the new instructions (they were tested with scripted steps, not with
real models), attaching files by hand in the app's window (the automated checks cover it), and macOS and Linux
computers.

## [1.0.5] - 2026-11-20

You can see what the agent is doing in the browser, and stop it right there.

- **Watch the agent work in the browser.** While the agent works in the page beside the chat, the page glows softly
  at its edges, the agent's own pointer moves to where it clicks or types and says what it is doing ("Clicking",
  "Typing", "Reading page text"), and a "Nervenet is working here" bar at the top has a **Stop** button that stops the
  agent at once. When the agent hands a step to you (a sign-in code, for example), the page is all yours.
- **One line in the chat for browser work.** Instead of a card for every step, the chat shows one row: "Using the
  browser", how long it has taken, the latest step and a small picture of the page. Click it to see the browser, or
  open it to see every step.
- **A more capable browser for the agent.** It points at things on a page more precisely (by what is on the page, or
  by the exact spot in a screenshot), fills in every kind of form field (text, dropdowns, checkboxes, dates), can read
  a page's console messages and network requests when you ask it to look into a website, can show a page at a phone's
  size, can zoom in to read small print, can upload a screenshot it took, and can record what it does as an animated
  GIF saved in the chat's folder.
- **It still asks first.** In Manual mode the agent asks before it acts on a website for the first time in a chat,
  and every time before it sends a file or a screenshot to a website.

Your chats, settings and keys are not changed by this update.

Not tested yet: a real model choosing among the new browser abilities on everyday websites (they were tested with
scripted steps on test pages), and the browser on macOS and Linux computers.

## [1.0.4] - 2026-11-20

A fix for Nervenet stopping in the middle of work. Everyone on 1.0.3 should update.

- **Fixed: "database is locked", after which nothing worked until a restart.** While Nervenet was working it could
  suddenly show "database is locked" (for example "Couldn't start a session"). From that moment new chats, messages
  and the work in progress failed until Nervenet was restarted. It showed up during long runs with many steps (it was
  seen in Auto mode with more than one agent working). The cause is removed, not worked around: everything Nervenet
  saves now goes through one orderly line, a save is always either finished or not started, and stopping a run can no
  longer leave one half done.
- **Other programs can't stop Nervenet from saving.** If a backup or sync tool is busy with Nervenet's data at the
  same moment, Nervenet waits for it and carries on. If it ever has to give up on one save, it says so in plain words
  and the next one works.

Your chats, settings and keys are not changed by this update.

Not tested yet: this version on macOS and Linux computers (the fix is the same code on every system), and a real
backup or sync tool holding Nervenet's data.

## [1.0.3] - 2026-11-19

A much smaller download, and remote access that works from your other devices.

- **Smaller and lighter.** Voice (talking instead of typing) and Token Saver are now downloaded only when you turn them
  on, so everyone else gets a much smaller installer, a quicker install and quicker updates, and neither takes disk
  space or memory unless you use it. Turning one on downloads it once, shows its progress, and it works straight away,
  without restarting Nervenet. If you already use them, Nervenet fetches the new versions by itself after updating.
- **Remote access from another device works.** Opening Nervenet in a browser on another computer or phone on your
  network showed a blank page after signing in; it now opens normally. Copy buttons work there too.
- **New versions are easy to see.** When a new version is out, a notice in the sidebar says so, with **Update** and
  **Skip** right there. Nervenet now looks for new versions each time it starts and every few hours, instead of once a
  day, so you hear about one sooner. (This shows from 1.0.3 on: install 1.0.3 once, and you'll see the next one.)
- **Voice gives memory back sooner.** When voice hasn't been used for a few minutes, the memory it took is released
  right away.

Not tested yet: downloading voice and Token Saver from this release on macOS and Linux.

## [1.0.2] - 2026-11-19

Nervenet starts every time, and a new Token Saver.

- **Nervenet always finishes starting.** Some people saw "Nervenet couldn't start" when a start took more than a
  minute, which happens most after installing, updating or restarting the computer. Nervenet now waits as long as its
  start is making progress. It also starts faster: it no longer reads thousands of its own files every time to check
  them, and the installer prepares it once. If a start fails, it tries again by itself. If it still can't start, you
  see **Try again** instead of a technical message. A slow start also tells you that the first start after an update
  or a restart can take a minute.
- **Nervenet Token Saver** (Settings › Token Saver, off by default). Turn it on and long results from your tools reach
  the model in a more compact form, so the same work uses fewer tokens. Lists of records, like the ones your connected
  apps and commands return, become a compact table; in our tests those results took a third to a half fewer tokens.
  Nothing is left out: a result that can't be made smaller without losing something is sent as it is, and files,
  searches and web pages always go word for word. It all happens on your computer, and your chat keeps the original
  results.

Not tested yet: Token Saver was tested with sample results, not with a real model reading the tables or with real
connected apps. The faster start was measured on one Windows PC.

## [1.0.1] - 2026-11-18

Connecting your apps got easier: more choice, less clicking.

- **Two ways to connect an app.** Many apps, such as Gmail, Google Drive, Slack, GitHub and Notion, can be connected
  directly or through Composio. When the agent suggests one, the card now offers both, side by side, with how each one
  signs you in (for example "Your own OAuth app" or a one-click sign-in through Composio). Pick whichever is easier;
  either one will do.
- **The agent can pick the actions it needs.** For an app connected through Composio, the agent can look through the
  app's actions and choose the ones the task needs, instead of you ticking them one by one. With your Composio key
  saved, they're added for you and you only connect your account. Without a key, they come ticked when you add it.
  Every action still asks before it runs, as your Composio setting says.
- **No limit on Composio actions.** Choose as many actions as you like (the limit was 32).
- **Recommended actions.** An app's page in Connectors › Composio starts with **Recommended**: the app's key
  actions, as Composio marks them. Opened from a chat, it starts with the actions the agent picked for the task
  instead.
- **Your Composio apps on the Installed tab.** Apps you chose Composio actions for now show on the Connectors page's
  Installed tab, next to your other connectors, with whether your account is connected.
- **A clearer message when a chat has too many tools.** Some models accept only a limited number of tools at once.
  If a model refuses for that reason, the message now says what to do: turn off the connectors this chat doesn't
  need (the + menu in the message box), or choose fewer Composio actions.
- **Updates you can see.** When a new version is out, a dot appears on your picture at the bottom of the sidebar
  ("Update available") and on Settings › About. About shows what's new, with **Update now** and **Skip this
  version**; the download shows its progress and can be cancelled. On Windows the installer now shows its progress
  while it works (before, nothing was on screen for a minute or two), Nervenet asks first if something is still
  running, and it tells you when it has been updated. Updating from 1.0.0 still works the old way: you'll see this
  from the next update on.

Not tested yet: these changes were tested with a stand-in for Composio, not with a real Composio account. If Composio
doesn't mark any key actions for an app, the Recommended choice doesn't appear.

## [1.0.0] - 2026-11-18

The first public version of Nervenet, for **Windows 10 and 11** (x64, and Windows on ARM through emulation), **macOS 14
or later** (Apple silicon and Intel) and **Linux** (x64 and arm64).

### Release

- Downloads for Windows, macOS (Apple silicon and Intel) and Linux, all on this repository's releases page.
- **Report a problem** in the profile menu and in Settings › About opens a new issue here, with your version filled in.
- Updates come from nervenet.app. Each daily check also counts the install anonymously: a random number, the version
  and the system, never your files or chats. Turning off automatic update checks turns the count off too.
- The Mac app isn't notarised by Apple: open it once through System Settings › Privacy & Security › Open Anyway.

Nervenet is a desktop AI agent that works in a folder on your computer, with the model you choose. It reads and edits
files, runs commands, searches the web and uses a browser. It asks you before risky steps. You can reach it from your
phone through messaging apps, or from a web browser on another device.

### 2026-11-17

- **Privacy** (Settings › Privacy, off by default) hides personal details from the model: emails, phone numbers, card
  numbers, IP and device addresses, links, and patterns you add. The model sees stable placeholders. Your chat, your
  tools and your history keep the real values.
- **Remote access** (Settings › Remote access, off by default) opens Nervenet in a web browser on another device,
  behind a password. It works on this computer only, or on other devices on your network too. The page counts the
  signed-in browsers and has Sign out everywhere.
- `nervenet --serve` runs Nervenet without a window, for a computer you reach only through a browser, such as a VPS
  through an SSH tunnel.
- ElevenLabs connects with a sign-in or with an API key.

### 2026-11-16

- **Plugins** add skills, subagents, slash commands and connectors as one bundle. You can install them from GitHub, a
  link, a folder, a .zip file or a marketplace. You turn them on and off on the Plugins page, or per chat in the + menu.
- Nervenet comes with **about fifty built-in plugins**, all off until you turn them on. They cover sales, marketing,
  finance, legal, support, product, HR, operations, small business, software development, data, video, voice and music.
- When you turn on a plugin that works with your tools (a CRM, email, a calendar …), it asks you to connect them.
- Ask the agent to make a plugin and it builds the plugin, then gives you a card to install it.
- Schedules choose which plugins their chats get.
- **Browser:** the agent works across tabs, and several agents can browse at the same time. It also scrolls inner
  panels and takes whole-page pictures, and Google's sign-in page accepts it.

### 2026-11-14

- **Speak** reads a finished reply aloud. It uses only voices installed on your computer.

### 2026-11-13

- **Goals:** give Nervenet an outcome and it keeps working on it by itself, in its own chat, until it is done. A goal
  card in the chat, a goal chip in the sidebar and the Goals page show what it is doing. You can Pause, Resume, Check
  now or mark it Done.
- **Voice:** the microphone in the message box types what you say. Voice notes sent through a messaging app are
  understood too. Speech is processed on your computer after a one-time download (about 486 MB), and the recording is
  never sent anywhere.
- You can delete, edit and retry messages.
- A stopped turn keeps a **Continue** card, and Continue never repeats a step that already finished.
- **Exit Nervenet** in the profile menu quits fully. It asks first only when work is still running.
- Finished background jobs show which chat started them.
- In Task Manager, every Nervenet process is named Nervenet.
- Fixed: layouts on small windows, sidebar scrolling, and a cut-off notice in narrow subagent chats.

### 2026-11-12

- **Auto mode:** Nervenet reviews its own actions before they run. It runs what your request covers, stops what it
  shouldn't do, and asks you only about the steps that are yours to decide.
- **Manual** mode asks you as before. **Bypass** runs tools without asking.
- **Browser tool:** the agent uses the built-in browser beside the chat while you watch. It opens pages, clicks, types
  and fills in forms with your sign-ins. For a sign-in or a code, it asks you to do that step yourself.
- **File requests:** the agent can ask you for a file it can't work without, or ask you to pick one of several files,
  with a preview.
- The main agent can read what each of its subagents did.
- You can sign in to Composio instead of pasting an API key.
- The About page links to Nervenet's Instagram.

### 2026-11-11

- **App lock:** a PIN, a pattern, a password or a pet code. It asks when Nervenet opens and when the app has been idle,
  the computer sleeps or the window is hidden. A recovery key gets you back in.
- **Connector suggestions:** the agent finds a connector for the task and shows a card in the chat. You connect it
  from the card and the agent carries on.
- The Connectors page has one search across your connectors, the catalog and Composio's apps.
- Connecting a messaging channel takes fewer steps. Each platform shows its own logo.
- A built-in coding skill gives the agent better habits for software work.
- Keyboard shortcuts show ⌘ on a Mac.
- The greeting no longer says "Good morning" in the middle of the night.
- Fixed: Gemini's usage was counted twice, and its parallel tool calls got mixed up.
- Fixed: a finished chat could still show as running.

### 2026-11-10

- **Folder memory:** for each folder you work in, the agent keeps notes about that project and reads them in every
  new chat there. A folder's own `AGENTS.md` is loaded too.
- The agent runs independent parts of a job in parallel subagents, and it is better at finishing the work it starts.
- **Studio file explorer:** browse the chat's folder in the Studio.
- When a provider limits the number of pictures in a request, Nervenet keeps the newest ones and tries again.
- Notifications are only for new events. Toasts appear at the top of the window.

### 2026-11-09

- **Messaging channels:** talk to Nervenet from Telegram, WhatsApp, Discord, Slack, Signal or SMS (Twilio), or start
  chats with signed webhooks.
  - Messages go into ordinary Nervenet chats.
  - Progress, approval requests, questions, files and results come back to the same conversation.
  - Unknown senders must be paired and approved in the app.
- **Continue** picks up a run that stopped before it finished.

### 2026-11-08

- **Connectors:** connect MCP servers by link or by command. Servers that need a sign-in open their sign-in page in
  your browser. Each tool call asks first unless you choose otherwise.
- **Composio:** choose free actions in apps such as GitHub, Gmail or Slack. Each call asks first.
- **Subagents:** the agent hands parts of a job to helpers (Explore, Plan, general-purpose, fork). Each helper has its
  own chat, which you can open read-only, and the Agent map shows their tokens and time.
- **Scheduled chats** start by themselves:
  - at a set time on chosen days, every few minutes or hours, once, or when you open your computer in the morning,
    afternoon, evening or night
  - with their own instructions, skills and connectors
  - missed runs run when Nervenet is back
- **Cron jobs and wake-ups:** the agent can come back to a chat later by itself.
- **Sign in with OpenRouter** (no key to paste), and **Continue with ChatGPT** to use a ChatGPT plan.
- The computer stays awake while the agent is working.

### 2026-11-04 to 2026-11-06

- **Skills:** folders of instructions that teach the agent a task. Over thirty come built in. You can add your own, or
  ask the agent to write one.
- **Memory:** the agent remembers your preferences across chats. A card shows each note it saves, with View and Undo.
  You can edit or delete notes in Settings › Memory, and one switch turns memory off.
- **Task list:** for multi-step work, a card shows what is done, what is in progress and what is still to do.
- **Widgets:** interactive cards in the chat, such as charts, comparisons, itineraries, recipes with timers, quizzes,
  step-by-step guides and the weather, plus live visuals the agent draws.
- **Branch a chat** to try a different direction.
- **Companions:** animated pets for each chat, in the sidebar, the header and the chat.
- Fixed: a closed video preview could reappear over the chat.

### 2026-11-03

- **Web search works without a key**, with numbered sources, site icons and citations in the reply. Tavily, Brave
  Search and SearXNG are optional.
- **Queue and steer:**
  - type while the agent works, and your message waits above the box and sends by itself when the agent is done
  - **Steer** gives it to the running turn
  - **Edit** takes it back
- **Live writing:** you see a file grow line by line while the agent writes it.
- Attach files by dropping them on the chat or pasting them.
- Usage for each turn, and a time on each message.
- Desktop notifications when a chat needs you or a run finishes.
- **Zoom** the whole app from 50 to 200 %.
- **Layout:** the chat and the Studio sit side by side with a divider, and the Studio can be expanded.
- The jellyfish logo.
- Builds work in Restricted mode on Windows: npm, node, git and Python run in the sandbox.

### 2026-11-02

The first working build.

- **Works in your folder.** Open a project folder, right-click a folder › *Open with Nervenet*, or run
  `nervenet <folder>`. The sidebar groups chats by folder.
- **Restricted mode by default:**
  - file tools reach only the open folder
  - shell commands run in a sandbox on your computer
  - *Allow All* is a per-chat choice that asks you to confirm
- **Asks before risky steps:** overwrites, writes outside the folder, destructive or unclear commands and sandbox exits.
  Each approval card shows the exact arguments, the paths it affects and a diff.
- **Tools:**
  - Read (text, PDF, Word, Excel, PowerPoint, notebooks and images), Write, Edit, Glob and Grep
  - shell commands (PowerShell, and Bash through WSL2)
  - WebSearch and WebFetch
  - AskUserQuestion, with background jobs you can read and stop
- **The Studio:** a panel that opens what the agent touched, formatted or raw:
  - web pages, Word, PowerPoint, Excel, CSV, PDF, Markdown, code, JSON, images, audio and video
  - diffs that are unified or side by side
  - running jobs with their ports
- **Any model:** 70 provider presets, local servers (Ollama, LM Studio and others) and any OpenAI-compatible API.
  - **Test connection** checks the key, the model, streaming, tools, images and reasoning.
  - When a provider rejects a setting, Nervenet offers a one-click fix.
  - Reasoning settings and request parameters are editable, with a request preview.
- **Long conversations:** automatic and manual compaction. A context meter shows the size of the latest request against
  the model's window, with input, output, cached and reasoning tokens.
- **Your keys stay yours:** they are kept in your system's credential store and never written to files or logs.
- Right-to-left text (Urdu, Arabic) in messages, file names and paths.
- A Windows installer, either for all users or for you only, with *Open with Nervenet* on folders, the `nervenet`
  command and automatic updates.

### Known limitations

- **Platforms:** most of the testing was on Windows 11 x64. The macOS and Linux versions are new and have had much less
  testing. There is no native Windows on ARM build; the x64 version runs there through emulation.
- **Providers:** only a few were tested against the real services. The other presets follow their providers'
  documentation. Continue with ChatGPT hasn't been tried against the real service yet.
- **Not yet tried with real accounts:**
  - messaging channels
  - Composio
  - connector sign-ins
  - remote access from other devices
- **WhatsApp linked by QR code** is unofficial and can get a number banned. The official Cloud API is the safe choice.
- **Not yet tested over long runs with real models:** subagents, goals and scheduled chats.
- **Remote access** uses plain http. Beyond your own network, put it behind a tunnel or a VPN.
- **Voice** accuracy depends on noise, accents and language.
- **Privacy** doesn't cover images.
- **The app lock** locks the app. It doesn't encrypt your files.
- **Context sizes** are estimates for providers that don't report usage.

[1.0.0]: https://github.com/Nervenet-AI/nervenet/releases/tag/v1.0.0
