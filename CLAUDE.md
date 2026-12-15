# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Pomodoro timer (focus, short break, long break after every 4th finished focus round) in one file, `index.html`, with its CSS and JavaScript inline. The single file is a requirement: don't split it up or add libraries or sound files.

Keep the plain-language comments that explain why, prefer simple constructs over clever ones, and explain how changes to the JavaScript work.

## Commands

There is no build step, linter, test suite or dependency to install. To run the app:

```
open index.html
```

To check the starting page without a visible browser, print its DOM after the JavaScript has run:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --user-data-dir="$(mktemp -d)" --dump-dom "file://$PWD/index.html"
```

This uses an empty profile, so it only shows a fresh focus session with the default minutes. Checking clicks, the beep or saved data needs a browser that can be clicked and reloaded.

To reach the end of a session without waiting, press Start and run this in the browser console:

```
endTime = Date.now() + 3000
```

## Architecture

The script is organized as numbered `STEP 1` to `STEP 8` comment sections. Keep the numbering consistent.

- **State** is the `let` variables in STEP 1. `render()` draws the time, tab title, mode labels, rounds, dots and Start/Pause buttons from them. Messages are the exception: handlers set `message.textContent` themselves, after `switchTo()` or `startCountdown()`, because both clear it.
- **`isRunning` and `hasStarted` differ when paused:** `hasStarted` stays true, which is how `handleSave()` knows to leave the current session's length alone.
- **Session changes** go through a few functions. `switchTo(mode)` drops the current session and prepares a stopped one, `startCountdown()` starts it, and `finishSession()` handles a session that reached 00:00.
- **The mode names `focus`, `shortBreak` and `longBreak` link everything:** `modeNames`, the keys of `minutes`, and the CSS classes `mode-focus` and so on, which set the `--accent` and `--tint` colors.
- **Storage** is two `localStorage` entries: `pomodoro-minutes` holds the three lengths, and `pomodoro-rounds` holds `{ date, rounds }`. The mode and time left aren't saved, so a reload always gives a fresh focus session.

## Behavior to preserve

- Never count ticks. `tick()` works out the time left from `endTime - Date.now()`, so late ticks can't add up to drift.
- The beep is booked on the Web Audio clock when the countdown starts, because browsers slow down `setInterval` in hidden tabs. Anything that stops a session early must call `cancelBeep()`. `makeSureItBeeped()` covers a beep that hasn't played by the end, such as after the laptop slept, without playing it twice.
- Create the `AudioContext` only from a click, or browsers block the sound. If audio fails, the timer must still work.
- Handlers that act on a running session call `tick()` first (Pause, Skip and the mode labels), so a session whose time is already up counts as finished.
- A session that ends by itself waits for Start. Skip starts the next session right away. The mode labels, Reset and New day leave the timer stopped.
- Only `finishSession()` adds a round. Skipping focus doesn't count and always leads to a short break. The Break label also gives a short break, and does nothing during a long one.
- Rounds from another day are dropped only when the page loads, so working past midnight doesn't wipe the count in an open tab. New day resets them by hand, after a confirmation.
- Missing or damaged saved data falls back to the defaults instead of causing an error. Lengths are whole minutes from 1 to 180.
- The four dots are written in the HTML, so changing `roundsBeforeLongBreak` means changing them too.
- Start and Pause disable themselves when clicked, so their handlers move keyboard focus to the other button.
