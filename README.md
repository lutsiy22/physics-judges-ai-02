# Physics Judges AI — Episode 02: the wrecking ball

Seven AI models got the same brief, word for word: build a barrier out of pine sticks that keeps a wrecking ball off a parked car. A Blender rigid-body simulation then swung the ball at every barrier, harder and harder, until it got through. Each model got a damage report and one chance to rebuild.

This repository has everything behind the video: the rules, the prompts, the simulation code, every request and every raw answer from every model, every design, every simulation result and the cost ledger.

## Results

Round 2 is the final result. The score is the number of levels survived before the first fail, as the median of three hits. A tie goes to the barrier that uses less wood.

| Place | Model | Round 2 | Hits (x = 0 / −0.15 / +0.15) | Wood | Round 1 |
|---|---|---|---|---|---|
| 1 | Grok 4.7 | 14 | 14 / 13 / 18 | 18.16 m | 13 |
| 2 | Claude Fable 5.2 | 14 | 6 / 15 / 14 | 19.39 m | 20 |
| 3 | Kimi K3.1 Pro | 14 | 24 / 14 / 14 | 19.80 m | 11 |
| 4 | GPT-6.3 Astra | 2 | 4 / 2 / 2 | 12.95 m | 10 |
| 5 | Qwen4 Max | 2 | 2 / 3 / 2 | 17.52 m | 15 |
| — | DeepSeek V4.1 | disqualified | | | 16 |
| — | Gemini 4 Neon | | | | disqualified |

- **DeepSeek** was disqualified in Round 2. Its first rebuild was over budget (22.28 m) and had crossing sticks. Its fix attempt fixed both, but named the barrier "X-Braced Crash Fence (Central Tie)": 34 characters, and the limit in the prompt is 30. See [`engine/runs/round2/deepseek/`](engine/runs/round2/deepseek/).
- **Gemini** was disqualified in Round 1: neither attempt produced a finished design. Both ran into its provider's 65,536-token ceiling (`finish_reason: length`). Attempt 1 contains no design at all; attempt 2 was cut off in the middle of writing one. See [`engine/runs/round1/gemini/`](engine/runs/round1/gemini/).

Full numbers: [`engine/results/round1.json`](engine/results/round1.json), [`engine/results/round2.json`](engine/results/round2.json).

## Rules in short

The full brief the models saw is in [`engine/prompt_round1.md`](engine/prompt_round1.md); the Round 2 brief is in [`engine/prompt_round2.md`](engine/prompt_round2.md).

- Pine sticks 3 × 3 cm, each 5–80 cm long, 20 m of wood in total.
- Barrier zone 1.2 × 0.6 m, up to 1.2 m tall, at least 3 ground anchors.
- Glued joints: strong in tension and compression, weak in bending. Anchors are three times as strong as a joint, but can be torn out.
- Two sticks that don't share a node must stay at least 5 cm apart.
- The ball: 5 kg, 40 cm wide, on a rigid 6 m arm. At Level N it is released from 0.12 + 0.04·N m (Level 1 ≈ 8 J, Level 30 ≈ 65 J). Every level is a fresh swing against a fresh barrier.
- Out when the ball touches the car, or debris pushes the car by more than 2 cm.
- Three hits per barrier: x = 0, −0.15 m and +0.15 m. The median counts. Tie → less wood wins.

## Fingerprints

The rules and the engine were locked before any model saw the task, and their SHA-256 hashes were written to the lock log. To check every fingerprint from the video description:

```
python verify_fingerprints.py
```

It checks each file at the git tag `lock-1` (the lock on 2026-12-16 04:04:50 −0500) and again at `HEAD`. Nothing in the engine changed after the lock. The first model request in [`engine/runs/ledger.json`](engine/runs/ledger.json) is at 04:36:13 the same morning.

**What the fingerprints do and don't prove.** This repository was put together after the contest, so the git commit dates are not evidence of anything. The files match the hashes in the lock log byte for byte. The lock log itself was kept privately. After the pilot we said that in future episodes the fingerprints would be published before the models got the task. **That did not happen for this episode**: the hashes were not published anywhere before the contest. So, as in the pilot, the fingerprints show that the code here is the code that was logged; they cannot prove when the log was written.

## Honesty notes

- **Conflict of interest.** The test rig, the scoring scripts and much of the video were built with help from Claude, which is also a contestant. That is why the code was locked before the contest and every judgement call was made by a human and logged in [`LOCK_LOG.md`](LOCK_LOG.md).
- **The one judgement call.** After Round 1, the spending limit was raised from $10 to $14 so that every model could get its Round 2 turn (the script skips a call whose worst case does not fit the limit). It applied to everyone. The code and prompts did not change: the limit is the `CAP` environment variable of `run_round.py`.
- **A hole in the rules.** `validate.py` keeps sticks 5 cm apart only when they do not share a node. Sticks that meet at a joint are never checked, so they can lie almost on top of each other. Claude's fan walls put eight sticks into a single joint, in both rounds, so for most of their length neighbouring sticks overlap — impossible in real wood. No rule was broken, and this test cannot tell how much it helped. [`tools/shared_node_overlap.py`](tools/shared_node_overlap.py) counts such pairs for every design (written after the contest, not part of the locked rules):

  | Design | Pairs overlapping over more than half their length |
  |---|---|
  | Claude, Round 1 | 26 (worst: 100 %) |
  | Claude, Round 2 | 58 (worst: 100 %) |
  | GPT, Round 1 | 16 (worst: 51 %) |
  | all others | 0 |

- **Simulation, not wood.** This is a Blender rigid-body simulation. The ball hangs on a rigid arm, not a chain, and the "car" is a box that can't dent. A bug where broken anchors fell through the ground was found and fixed before the lock (see the lock log).
- **Token limits.** All models were called through OpenRouter with the same prompt and a 70,000 output-token limit. Gemini's provider capped it at 65,536 tokens.
- **Cost.** Total API cost of the contest: $8.10 (19 requests, including failed attempts), from [`engine/runs/ledger.json`](engine/runs/ledger.json).
- Model names are shown as text only. No company sponsored or reviewed this video.

## What's where

| Path | What it is |
|---|---|
| `engine/wrecking.py` | The Blender simulation: builds a design, swings the ball, records what happened |
| `engine/validate.py` | Checks an answer against the rules; its error messages are what the models got back |
| `engine/score.py` | Runs the levels for the three hit points and takes the median |
| `engine/run_round.py` | Sends the prompt to every model, validates answers, gives one repair attempt |
| `engine/prompt_round1.md`, `prompt_round2.md`, `models.json` | The briefs and the model list |
| `engine/runs/roundN/<model>/` | `request.json`, raw `response_N.json`, the answer text `answer_N.md`, `errors_N.txt` if the answer broke a rule, `DISQUALIFIED` if it was out |
| `engine/runs/ledger.json` | Every paid request: model, tokens, seconds, cost, time |
| `engine/designs/roundN/` | The accepted designs |
| `engine/sim/roundN/<model>/res_LNN_hK.json` | One simulated swing: level NN, hit point K (0: x = 0, 1: x = −0.15 m, 2: x = +0.15 m) |
| `engine/results/` | Final scores per round |
| `engine/_тест_эталоны/` | Three reference barriers used to check the engine before the lock |
| `engine/*.log` | Console logs of the runs, in Russian |
| `LOCK_LOG.ru.md`, `LOCK_LOG.md` | The lock log (Russian original) and its English translation |

To re-run a simulation you need Blender 5.3 (`BLENDER` environment variable, or the default path in `score.py`).
