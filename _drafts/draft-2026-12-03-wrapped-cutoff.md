---
layout: single
title: "When Does Spotify Wrapped Stop Counting?"
description: Using Last.fm scrobbles to reverse-engineer the time window behind Spotify's "Your Top Songs 2026".
toc: true
date: 2026-12-03
collection: posts
tags:
  - spotify wrapped
  - last.fm
  - ranking metrics
  - music
---

_Follow-up to [How Wrong Was Spotify Wrapped?]({% post_url 2025-12-01-spotifyvslastfm %})_

## The question

My Wrapped 2026 #1 was "12 to 12".
It was my top song on Last.fm early in the year, but for the last few weeks it wasn't even in my Last.fm top 3.
Last.fm is connected to my Spotify account, so they should be counting the same plays.

One explanation: Wrapped landed before the year ended, so it can't be counting Jan 1 → Dec 31.
If the window is different, the ranking is different.
So which window is it? I don't know the start, the end, or the length.

## Hard constraints

- The playlist contains a track released on **Sep 18, 2026**, so the window can't end before that.
- Spotify's note on "Almost, So Close, Maybe" says "Your biggest day for this track was **25 October**", so Oct 25 is inside the window.

## First attempt: ranking metrics

Idea: scan every (start, end) pair, take my Last.fm top 100 for that window,
and see which one looks most like the "Your Top Songs 2026" playlist,
using the same metrics as the previous post (Jaccard, Kendall Tau, Spearman, RBO, composite).

![Metrics vs window end]({{ '/assets/spotvslast26/end_sweep.png' | relative_url }})

- Jaccard (which songs) peaks on **Oct 25**, stays high until Nov 1, then drops.
- Kendall and Spearman (their order) peak later, around **Nov 9**.
- RBO jumps around: it peaks Oct 13 – 20, then falls.
- Composite follows RBO and peaks at **Oct 19**.

![Composite score by start and end]({{ '/assets/spotvslast26/heatmap.png' | relative_url }})

Start around Jan 1, end somewhere between late October and mid-November.
The metrics disagree with each other, which is not great.

## Second attempt: violations

Rank metrics weren't built for this, and there are ~30 tracks tied at rank 100 (~6 plays each),
so who makes the Last.fm top 100 depends on tie-breaking.
A more direct test: count the pairs where a track *not* on the playlist has more Last.fm plays than a track *on* it.
For the true window this should be ~0.

![Violations vs window end]({{ '/assets/spotvslast26/violations.png' | relative_url }})

- A big step down on **Oct 25** (282 → 103), the same Oct 25 Spotify told me about.
- Then a flat floor until **Nov 17**, and a jump on Nov 18 (83 → 114). The minimum is Nov 4 (70), but it's inside the noise of the floor.
- The floor never reaches 0: Last.fm and Spotify count differently.

![Violations by start and end]({{ '/assets/spotvslast26/violations_heatmap.png' | relative_url }})

Better: start Jan 1, end somewhere in **Oct 25 – Nov 17**. Still a three-week range.

## The data was there all along: listen counts

Then I noticed that the playlist in the Spotify app shows a **listen count** for every track ("12 to 12 · 23 listens").
That changes everything: I no longer have to compare rankings, I can compare **numbers**.
For the true window, each track's Last.fm count should match its Spotify count.

I copied all 100 counts from the app and, for every window, measured the mean gap between the two counts per track.

![Per-track count error vs window end]({{ '/assets/spotvslast26/counts_end_sweep.png' | relative_url }})

| window end | exact matches | within ±1 play | mean gap (plays) |
| --- | ---: | ---: | ---: |
| Oct 24 | 28 | 60 | 1.31 |
| Oct 25 | 42 | 76 | 0.88 |
| Nov 4 | 54 | 94 | 0.54 |
| **Nov 15 – 17** | **63** | **95** | **0.44** |
| Nov 18 | 60 | 93 | 0.51 |
| Nov 25 | 56 | 88 | 0.61 |

The error drops on Oct 25, keeps dropping until **Nov 15**, stays flat to Nov 17, and goes up from Nov 18.
At that window, my total Last.fm plays for these 100 tracks are within 1% of Spotify's.

![Count error by start and end]({{ '/assets/spotvslast26/counts_heatmap.png' | relative_url }})

The start is just as sharp: Jan 1 (mean gap 0.44) clearly beats Dec 25 (0.62) and Jan 5 (0.64).

**Wrapped 2026 counts Jan 1 → ~Nov 15** (give or take a day; Last.fm timestamps and Spotify's day boundary may be in different time zones).

![Spotify vs Last.fm counts per track]({{ '/assets/spotvslast26/counts_scatter.png' | relative_url }})

(Points are jittered slightly so overlapping tracks stay visible.)
That's much closer agreement than any of the ranking metrics suggested.

## So what about my #1?

![The race for #1]({{ '/assets/spotvslast26/top_race.png' | relative_url }})

- "12 to 12" led my Last.fm year from February to September. Its last play was Oct 13.
- At the cutoff, Spotify counts **23** plays, Last.fm has **21**: two missing scrobbles. It's one of only five tracks that are off by more than one play.
- "So Easy (To Fall In Love)" also has **23** on Spotify, and Last.fm agrees exactly. So my #1 is a **tie** that Spotify broke in favour of "12 to 12".
- On Last.fm at the cutoff it was So Easy 23, "Almost, So Close, Maybe" 22, "drop dead" 22, then "12 to 12" at 21. Two missing scrobbles are exactly what pushed it out of my Last.fm top 3.
- A trap I fell into on the way: my first pass merged "Dracula - JENNIE remix" into "Dracula", and the acoustic and live versions into "Almost, So Close, Maybe".
  That made both look like clear leaders with 25 plays. Spotify counts versions as separate tracks; counted the same way, Dracula is 20 on both services.

So Wrapped wasn't wrong about my year.
The top six are separated by two plays (23, 23, 22, 22, 21, 21 on Spotify), and a couple of missed scrobbles are enough to reshuffle them.

## Why the ranking metrics struggled

- **The window signal lives at the bottom of the list.** Moving the end date by a few weeks adds a play here and there; it changes who sneaks into the top 100, not the order of the top 10.
- **The top is a near-tie.** RBO is top-heavy, so it mostly measures how near-tied tracks happen to swap places. That's why it jumps around (peaking Oct 13 – 20 for no window-related reason), and probably why it's much lower than in 2025.
- **Membership at rank 100 is decided by ties.** About 30 tracks share the last spot, so Jaccard moves in steps that partly reflect tie-breaking. It peaked on Oct 25, three weeks early.
- **The order metrics got closest.** Kendall and Spearman peaked around Nov 9, under a week from the answer.
- **The composite followed RBO's spike** and picked Oct 19, almost four weeks early.
- **Violations** was the right idea (it tests what "top 100" means and uses counts, not ranks), and its range contained the answer. With actual counts, the per-track comparison pins it down.

## Caveats

- Spotify counts a play after 30 seconds; Last.fm scrobbles after half the track or 4 minutes. So Spotify should count a bit more, and when the two disagree it's usually that way.
- Last.fm only sees what I scrobble. I probably have some Spotify plays it missed, and Last.fm has some plays Spotify doesn't count.
- Track names are normalised by a script: "feat." and "Remaster" suffixes are dropped, but remix, acoustic and live versions stay separate tracks. One Hebrew track had its artist in Hebrew on Last.fm and in English on Spotify, so it needed an alias.

## TODO

- Request the Spotify extended streaming history and check the cutoff directly.
- "After All" has only 9 listens but its note says "Your #1 song for over a month before another one took over". Which window is *that* using?
- Compare against Wrapped 2024/2025 windows.
