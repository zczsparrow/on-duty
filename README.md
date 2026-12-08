# On Duty

**A desktop pager that asks my AI agents whether anything needs me, and only buzzes when something does.**

[**Try it live →**](https://zczsparrow.github.io/on-duty/) · Part of the Playground on my portfolio, [chunzign.com](https://www.chunzign.com/playground/on-duty)

![On Duty: a felt board of notes from Gmail, Muse, Claude and LinkedIn](on-duty.jpg)

## The problem

I hand a lot of my job search to AI agents. Claude scans job posts, GPT reviews my resumes, Muse submits applications, and an agent sorts my email. Each one lives in its own window, so I became their inbox. Many times a day I opened each one to ask the same question: *is anything waiting on me?*

## The insight

I didn't need more notifications. I needed **certainty**: who is waiting on me, and is everything else handled? As long as I wasn't sure, I kept checking.

## The design

- **A pager that only buzzes when it matters.** It asks every agent on a schedule. When one needs me, it nudges once, gently. The rest of the time its screen just says how many agents it asked.
- **A note from each agent.** Every request is a paper note, *From: Muse, To: you*, pinned with that agent's badge. Agents with nothing for me are listed as all clear.
- **One column per agent.** On a busy day each agent's most urgent note sits on top and the rest peek out underneath, so everything is readable at a glance. Tabs open one agent's full page.
- **Later, not overdue.** A note I can't handle today slides into a *Later* pocket and comes back on its own tonight, tomorrow or next week.
- **Notes to self.** I can pin my own handwritten reminder next to the agents' notes.
- **Calm on purpose.** Soft motion, quiet sounds synthesized in the browser, and a clear *Nothing for you. Go outside.* when the board is empty.

It took six rejected directions to get here: a tear-off calendar, a native macOS widget, a split-flap queue board, a ticket rail, a signal light and a black pager. The final version keeps one material family: cream plastic, felt and paper.

## Try it

1. Click the pager to unfold the board.
2. Tick a note when it's done (you can undo), or choose **later**.
3. Use **+ Note to self** to pin your own reminder.
4. The buttons in the top-right corner ask the agents again, mute the sound, or start over.

Everything shown is demo data. Your ticks and notes are saved only in your own browser.

## How it's built

- One self-contained `index.html`: HTML, CSS and vanilla JavaScript, no build step.
- Sounds are synthesized with the Web Audio API, no audio files.
- URL options: `?embed=1` for embedding, `?open=1` to start with the board open, `?tab=gmail` to open one agent's page.
- In my own copy, a private data file replaces the demo data, and my agents update it.

Designed and art-directed by Chunzhi Zheng, built with Claude Code.

## Credits

- Brand icons from [Simple Icons](https://simpleicons.org) (CC0). Gmail, Claude, OpenAI, LinkedIn and Muse are trademarks of their owners and appear here only to show where each note came from. The Muse avatar is from Meta's Muse announcement.
- Fonts from Google Fonts: Caveat, DM Sans, DM Mono and DotGothic16.
