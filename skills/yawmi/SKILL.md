---
name: yawmi
description: Turn a messy brain dump about someone's day into يومي (Yawmi), an interactive Arabic task app they open and tick off, with checklists inside tasks and results for the day, week and month. Use it when a person unloads what they have to do, says their head is full, or asks to organise their day. Triggers include يومي, افتح لي يومي, رتب يومي, سوّ لي يومي, راسي زحمة, عندي مهام كثيرة, فضفض, "yawmi", "plan my day" and "make me a task app". Also use it to add tasks to a Yawmi app made earlier.
---

# يومي (Yawmi)

The person tells you what is on their mind. They get back a working app, not a list in the chat. The app is already written in `assets/app.html`. Do not redesign or rewrite it. Your work is the tasks.

Speak the person's language and dialect. Keep replies short.

## 1. Get the dump

If they have already said what they have to do, start. Do not ask whether they want it organised. If they only ask to open it («افتح لي يومي», «سوّ لي يومي») and named no tasks, do not ask anything: make the app now with no tasks (step 3), and tell them to write or say what they have in the box «وش في راسك؟», then press «رتّبها لي».

Never ask more than one question before building.

## 2. Sort it into tasks

Write a JSON array. One entry per thing to do:

```json
[{"title": "أشتري الأغراض", "day": "2026-01-31", "time": "15:30", "items": ["حليب", "خبز"]},
 {"title": "الجيم", "day": "2026-01-31", "time": "18:00", "items": [], "repeat": "daily"}]
```

- `title`: short, in the person's own words. Do not make it formal.
- `day`: `YYYY-MM-DD`, worked out from the person's local date. Spread the tasks over the days they said: today, tomorrow, the day after, a weekday, or any date up to a year ahead. No day said means today.
- `repeat`: `daily` or `weekly`, only when they say it recurs, with `day` as its first date. One entry for the whole repetition, never one per day. For any other recurrence, add the next few dates as separate entries. Otherwise leave it out.
- `time`: `HH:MM`, 24-hour. Keep a time they gave exactly. Otherwise suggest one: check the current time and use only later times, put errands in one trip, leave room to eat, and do not overlap. Use `""` when no time fits.
- `items`: only parts they actually named, such as the things to buy. Otherwise `[]`. Never invent any.
- Lose nothing, however small. Count the things in the dump and check the count against your list.
- If a word is unclear, use your best reading and say so in the final reply.

## 3. Make the app

Use the first way that this session allows.

**A. An Artifact tool that accepts `capabilities`.** Copy `assets/app.html` to a working file, unchanged, and publish it with:

- capabilities: `{"db": {}, "user": {}, "sample": {}, "dictation": {}}`
- icon: `sun`

Leave the page's `seed` block as `[]`, so no personal task is written into the page. Then, if a tool for the artifact's database is available, save each task as its own document in the collection `data/users/me`, with an id such as `t-1`:

```json
{"day": "2026-01-31", "title": "أشتري الأغراض", "time": "15:30",
 "items": [{"t": "حليب", "d": false}, {"t": "خبز", "d": false}],
 "done": false, "doneAt": 0, "moved": 0, "at": 1}
```

A task that repeats is saved as one rule instead, with id such as `k-1` (letters, digits and hyphens only):

```json
{"rule": true, "day": "9999-12-31", "rep": "daily", "from": "2026-01-31", "until": "",
 "title": "الجيم", "time": "18:00", "items": [], "at": 2}
```

`rep` is `daily` or `weekly`, `from` is the first date, and `day` is always `9999-12-31`. `at` counts up from 1. That collection is private to the person. If there is no such tool, give them their dump back as text to paste into the box «وش في راسك؟» in the app.

**B. No such tool: make a file.** Copy `assets/app.html` to `yawmi.html`. Put `<!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>body{margin:0}[hidden]{display:none!important}</style></head><body>` before its content and `</body></html>` after it. Replace the `[]` inside `<script type="application/json" id="seed">[]</script>` with your JSON array, writing every `<` as `\u003c`. Give them the file to open in a browser. Say that tasks are saved in that browser only, and that voice and automatic sorting inside the app work only in way A.

## 4. Hand it over

Two or three sentences: the app is ready, how many tasks are in it and on which days, and that they tap the circle to tick one off, tap a task to open its checklist, and find their day, week and month under «إحصائياتي». Mention anything you were unsure of.

## Adding to an app made earlier

If the person has a Yawmi app already, add to it and do not make a second one, or their results start again from zero. In way A, add documents to its database and leave the existing ones alone. Otherwise tell them to write the new tasks in the box at the top of the app.
