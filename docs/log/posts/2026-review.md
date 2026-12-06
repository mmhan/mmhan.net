---
date: 2026-12-06
categories: [Career, Software Engineering]
slug: 2026-review
---

# 2026 in Review: The Year Code Got Cheap

Last year I [refactored myself](2025-recap.md). This year, the industry refactored the job out from under me:
writing code stopped being the hard part. An agent can now write a day's worth of mostly-correct code in the time
it takes me to find my mug, and most of 2026 was spent figuring out what's left for me once it does.

<!-- more -->

## Craft When Code Is Cheap

After a long drive home in late October, I sat down and wrote some notes. They open with an uncomfortable
admission: my favourite party trick, fast and clever problem-solving, isn't worth what it used to be.

For most of my career the craft lived in typing the correct code. Knowing the trick, remembering the API, holding the whole
function in my head like a juggler with one ball too many. An agent now does a passable impression of all of that
before my coffee has cooled. It's a bit like spending years perfecting your handwriting and then someone invents
the printing press. (A printing press that occasionally makes things up with total confidence, but still.)

What it can't do is decide. It doesn't know which feature is worth building, which shortcut is a landmine with a
six-month fuse, or which of its own confident answers is wrong. That part is still mine, and to my mild surprise,
it turns out to be most of the job. The craft didn't disappear. It moved upstream, from writing code to judging it.

## Wading Through "Marsh Requests"

Nowhere did I feel that shift more than in code review. Somewhere this year I started calling them **marsh
requests**: merge requests so large, and so obviously generated, that wading in means getting stuck up to your
knees. Last year I was campaigning against the classic "LGTM" on a 2,000-line PR. This year, 2,000 lines was a
quiet Tuesday afternoon.

The temptation with a marsh request is to be heroic about it: read every line, leave forty comments, quietly fix
the naming on the way out. I've played the janitor before, and my eyes have filed a formal complaint. So I stopped.
Instead:

- **Ask for a split.** If a change can't be reviewed in one sitting, it isn't ready for review. Splitting it is
  the author's job, and conveniently, the agent that wrote it can do the splitting too.
- **Push the proof back.** Whoever generated the code owns showing that it works: tests, a run, a screenshot,
  whatever fits. The reviewer shouldn't be the first person to ever execute it.
- **Challenge the shape first.** If the architecture is wrong, line comments are rearranging deck chairs. I now
  start with "should this exist, and should it live here?" and only then put on my reading glasses.

None of this is new advice, to be honest. What's new is that the price of ignoring it went up by an order of
magnitude.

## 40,000 Hours: Craft vs. Climb

In November, purely out of curiosity (and definitely not as a form of procrastination), I did some
back-of-the-envelope maths. Since 2009, I've put roughly **40,000 hours** into this work. Around 8,000 of those
were extra: early-morning flow sessions, evenings reading about new tech, side projects nobody asked for.

The honest conclusion stung a little. Those extra hours built craft, not a title. What actually moved my title
was scope that leadership could see: problems that crossed teams, decisions other people leaned on, work that
showed up in the rooms where promotions get discussed. Both matter. They're just not the same currency, and for
years I'd been paying in one and expecting change in the other.

I reached **Staff** this year. That's the whole paragraph about it, because promotions are a lagging indicator:
by the time the title arrives, you've been carrying the weight for a while. The first feeling was "finally". The
second, and the more interesting one, was "what next?"

## Builder Mode vs. Spectator Mode

In January I woke up at 4am, coded until 7, and wrote down a line I've come back to all year: **"I have already
won the day."** The point wasn't to celebrate. It was a warning label. Carrying on past that point isn't getting
ahead; it's borrowing energy from tomorrow at a terrible interest rate.

So I started telling two modes apart. **Builder mode** is refactoring, designing, making things: high reward,
high energy cost. **Spectator mode** is the low-cost stuff: running an analysis, reading the code, watching the
system rather than rebuilding it. When I'm running low, spectator mode is still progress, and it doesn't leave me
with a bill to pay.

Last year's lesson was that a pace you can't sustain isn't a pace. This year's version is smaller and more
practical: spend builder mode on the early hours, and give myself permission to spectate when the tank is low.

## Taking the Craft Home

The notes from October ended with a plan: if agents were taking over the clever problem-solving, I'd keep it alive
in my own lab. That became **Hubble**, a new tower with enough GPU to run models locally, and an agent with fences that 
now handles some of my personal admin.

The fences are the interesting part. The agent can do a lot, but there are things it may only propose, things a
human has to review before they happen, and a few things I won't hand over at all. It's the same judgment as
reviewing a marsh request, with my own life as the codebase. (The codebase is messier than I'd like to admit.)

That's where I'll pick up in 2027: what it looks like to run agents on your own life, and how to decide what stays
yours.

And maybe, just maybe, I'll take my actual holidays this time. Again.
