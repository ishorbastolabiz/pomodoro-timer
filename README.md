# Pomodoro Timer

A focus timer that alternates work sessions with short and long breaks.

**Live:** https://ishorbastolabiz.github.io/pomodoro-timer/

## Who it's for

Anyone who works or studies better in timed sessions.

## Features

- Focus, short break and long break, with a long break after every fourth finished focus round
- Start, pause, reset and skip
- Adjustable session lengths
- A beep when a session ends
- Counts the rounds you finish each day
- Keeps correct time in a background tab

## How it's built

One HTML file with its CSS and JavaScript inside, and no libraries. The beep uses the Web Audio API.
Hosted on GitHub Pages.

## Run it

There is nothing to install. Download the repository and open `index.html` in a browser.

## Data and privacy

Session lengths and the day's round count are saved only in your browser (`localStorage`). Nothing is
uploaded.
