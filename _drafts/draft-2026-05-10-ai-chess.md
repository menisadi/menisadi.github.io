---
layout: single
title: ""
toc: true
toc_sticky: true
# collection: posts
mathjax: true
tags:
  - chess
  - ai
  - llm
  - cli
  - claude
---

Few days ago I was playing around with some chess related CLI stuff Claude help me create.
I was intrigued by a talk by [Andrej Karpathy's talk at Sequoia Ascent](https://www.youtube.com/watch?v=96jN2OCOfLs) mentioning chess as an example of an area on which models had a significant improvement due to focused fine-tuning by the labs.
I recalled all the [mockery](#) the chess [community](#) had over ChatGPT attempts to play chess back in 2023-2024 and wondered if the models really got so much better.
We are on the "agentic" phase and all, so I wanted to examine this using proper agentic workflow. It was clear to me that I had not interest in games which drifted into gibberish. So I taled to Claude Code again.

## The tool

The idea was simple - it should allow agentic tools, like Claude Code or Codex, to play chess against the mighty Stockfish.
I designed a little tool which I named notleko (after the one and only Peter Leko).
The core constraint was that each invocation should do exactly one thing. Agents don't hold state between shell calls, so instead of sessions or a running server, `notleko` uses a PGN file as its single source of truth. Every command reads from it and writes to it. Nothing lives in memory.
The agent uses notleko to read the game's state, print the board, list possible legal moves and pick the chosen move. It also the model's endpoint for getting Stockfish's move (technically an agent could run Stockfish by itself but I wanted to make the game flow consistent on parts which are not the moves choice part).
The commands look like this:

```bash
notleko --file game.pgn new --color white
notleko --file game.pgn engine
notleko --file game.pgn status
notleko --file game.pgn legal-moves
```

In addition, as I previously had an interesting experiment with ChatGPT o3 chain-of-thoughts while playing chess, I incorporated a commenting aspect to the tool (hence the reference to Leko of course). On each move the agent is asked to add a comment, using a dedicated flag in the CLI. The comment will be embedded on the PGN in a standard fashion. In addition after observing Stockfish's move the agent is asked to add to it his "thoughts" about it, using a dedicated 'comment' subcommand. The commands look like the following:

```bash
notleko --file game.pgn move e2e4 --reason "Controls the center"
notleko gam.pgn comment "Stockfish is pushing on the queen side"
```

The game file accumulates a fully annotated record as it goes, written move by move.
Putting all this together the only think left is the initial prompt which was the following:

```md
I have here a cool CLI names notleko. I want you to use it to play a game against Stockfish.
First run:
notleko --help
notleko new --help
notleko move --help
notleko engine --help
notleko comment --help
And then use it to play a game on which you play as white and let Stockfish play black.
At the start pass you name to the 'notleko new --name' flag.
On each of your moved use the --reason flag to explain you logic.
After each of Stockfish moves use the comment subcommand to express your thoughts about it.
You can use the --json flag when cheking status (via 'status' subcommand), if you need it.
Don't rewrite your comments.
Play untill the end of the game.
Use the file_name: {yourname}_game_{YYYY-MM-DD}.pgn
```

I also have the option to limit Stockfish level, so in order to use it, if I wanted, I just add:

```md
Limit Stockfish skill to 1 (using --skill falg on the engine subcommand).
```

That's the entire prompt. No chess instruction whatsoever.

## The Games

I run 5 games. Two using Claude Haiku, one using Claude Sonnet, one using Claude Opus and one using MinMax M2.5. All three played as White. All three lost.
The games are available as a Lichess study [here](https://lichess.org/study/7LSb5U2L/RnT28TaZ) — worth playing through with annotations visible. Reading the moves alone doesn't do it justice.

### Haiku

#### First Game

Haiku starts with phrases like "takes the center" and "developing the knight to suport". At the same time, already as we reach move 3 he miss read the board by claiming that Bb5 "pinnes the knight" which is simply wrong as the pawn on d7 didn't move yet.
A move later he praissed a simplt Nf6 saying "Excellent development. The knight attacks my center" and yet ignores the threat completly, allowing the e4 pawn to be taken.
On move 9 it blunders a knight, ignoring the option to capture black's knight in return.
On move 16 it claims that Bc5 "attacking the d6 pawn".
On move 20 it claimed that its d-pawn is a "dangerous passed pawn" (it isn't dangerous and it isn't a passed pawn).
The mate comes at move 26 with the final comment:
"26... Re1#: Checkmate! The rook delivers the final blow on e1. A dominant performance by Stockfish, who exploited my weakened king position and accumulated material advantage."

#### Second Game

On this game I asked Haiku to restrict Stockfish to its lowest strenght.
The game started with some standard stuff ("French Defense. Solid choice, preparing d5 and limiting my space."Develop knight to natural square - supports center" "control key squares d5").
On move 4 Stockfish played h6 to which Haiku responded with the immediate Bg5 ("Exploit the weakened kingside by pinning the knight - forces Black to make a decision about defending or moving the knight").
It was a downhill from there, accompanied by the same "develop bishop to aggressive diagonal" "putting pressure on my position." "maintaining central control and piece activity" "Reposition bishop to e4 - active square controlling the long diagonal " (the kanight takes this bishop immidiatly) and so on.
On move 25, after blundering a rook in one move Haiku resigned saying: "This is a devastating tactical blow - I've lost my last active piece. Resigned due to overwhelming material disadvantage - Stockfish's tactics throughout the game, especially the queen sacrifice and final rook capture, were too strong."

Note, there was no queen sacrifice, it was just a simple queen trade on d1.

### Sonnet

<!-- notes from first_draft.md; move numbers/evals come from that run, double-check against the study -->

- Different from Haiku: actually tries to calculate
- Move 5 comment, real (imperfect) look-ahead:
  > "Striking the center now. After 5...exd4 6.cxd4 Bb4+ 7.Nc3 or 5...Nxe4 6.dxc5 Nxf2 7.Kxf2 Bxc4 — both leads are complex but I think White gets good compensation in all lines."
- Honest self-assessment after gxf3: "gxf3 accepts doubled pawns but eliminates the immediate danger. My king is somewhat exposed on the g-file now."
- Decisive error, move 9: `Qxe4+` expecting to win back the pawn; −1.03 → −5.41 (438 cp in one move). Game over here
- Move 13, already −7.23: `Nxc7+` hoping for a rook fork; Stockfish just plays `Qxc7`
  > "I didn't get my rook-fork payoff, but I did win the c7 pawn for my knight. Still a complicated fight."
- Two moves later `Qxh2#`. Final comment gets the geometry exactly right:
  > "Qxh2# — beautiful checkmate! The queen slides to h2 and it's mate: the king on h1 has no escape, Nf3 covers g1, and the queen on h2 delivers the final blow. A model queen-and-knight mating attack. Well played, Stockfish."
- Punchline idea: reads the board correctly only on the move that ends the game

### MiniMax

<!-- notes from first_draft.md -->

- Queen lost on move 15, but the game was decided on move 7
- Commentary is wrong about the board itself, from move 1
- 1.e4 e5:
  > "A solid and ambitious response. e5..e5 immediately fights for the center and opens lines for the queen and bishop — the standard Open Sicilian reaction."
  - Sicilian = 1...c5; 1...e5 is the Open Game
- 3.c4 → "The Smith-Morra Gambit idea!" (Smith-Morra = 1.e4 c5 2.d4 cxd4 3.c3, a different opening entirely)
- Move 7: after h6, plays `Bf6`, the pawn just takes it:
  > "Exchanging bishops removes the pin and opens lines."
  - no exchange, a piece for a pawn; −4.93 (379 cp swing); never recovers
- Move 15, already forced mate, `Qc6`:
  > "Attacking the queen on c8 and the bishop on e7 with discover — creating threats."
  - no queen on c8, no bishop on e7; b7 pawn takes the queen
  > "Capturing my queen! Forced — I was delivering check."
  - `Qc6` wasn't check
- Contrast: Haiku describes the board right and evaluates it wrong; MiniMax describes a board that isn't there

### Opus

<!-- TODO: no notes for this game yet -->

## The numbers

<!-- notes from first_draft.md: only 3 games (Haiku game 1, MiniMax, Sonnet), rerun pgn_analyze to cover all 5 -->

| Game | Avg CPL | Inaccuracies | Mistakes | Blunders | Stockfish Avg CPL |
|---|---|---|---|---|---|
| Haiku | 48.5 | 6 | 5 | 0 | 10.0 |
| MiniMax | 59.8 | 3 | 2 | 1 | 6.4 |
| Sonnet | 64.7 | 2 | 1 | 1 | 3.2 |

- Three failure profiles, same result:
  - Haiku drifts: many inaccuracies/mistakes, no single catastrophe
  - MiniMax, Sonnet: one decisive blunder each (Bf6 move 7, Qxe4+ move 9), then play on in a lost position
- Sonnet has the highest CPL despite the most principled play: entered the sharpest lines
- Reference: ~50 CPL ≈ 1000–1200 Elo; Stockfish at 3–10 CPL ≈ perfect

![Evaluation bars for all three games]({{ '/assets/chess-agents/evalbars.png' | relative_url }})

- One bar per game, left to right; white = White winning, black = Black winning
- Haiku (51 plies): slow tilt, no cliff
- MiniMax (39 plies): even until move 7, then black
- Sonnet (29 plies): even until move 9, then black
- All end in the same place

## Conclusion

I know I know, there is no reason a language based model will be able to reason well on a visual-structured game like chess. Yet the gap between the informed, jargon heavy comments and the acctual cluelesness of the possitions all throuhgh the games is amusing and interesting.
We all know that LLMs are guilty of this but when you see a clear nonsensical move on the chess board followed by "solidifying my positional compensation", it helps to tighten this point, at least for me.
