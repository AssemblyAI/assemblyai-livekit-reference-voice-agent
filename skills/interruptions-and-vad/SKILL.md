---
name: interruptions-and-vad
description: Tune what counts as speech (STT 3.7 Realtime Agent's VAD threshold) and how the agent handles being interrupted (barge-in). Use when setting up an agent for a noisy or quiet environment, when background noise, TV, other people or echo make the agent stop talking or hear things, when quiet speakers aren't heard, when interruptions feel slow or too eager, or when some messages must not be interrupted.
---

# Interruptions and VAD

STT 3.7 Realtime Agent decides when the user is speaking, and its speech detection drives interruptions too: the agent runs with `vad=None`, so there's no local VAD to keep in step. Its `SpeechStarted` only fires once there are real words, so background noise alone doesn't cut the agent off.

The threshold for what counts as speech is the STT's `vad_threshold`, `0.2` by default. To change it, add it to `assemblyai.STT(...)` in `src/agent.py`:

```python
assemblyai.STT(..., vad_threshold=0.3)
```

## Ask

- Where will users be? A quiet room, a car, the street, a busy office or call center, a shop floor, a kiosk?
- On what device: phone handset, headset, laptop or speakerphone?
- Can the agent hear itself (speakerphone, laptop speakers without echo cancellation)?

## Choose

| Situation | What to do |
|---|---|
| Quiet room, headset or phone | Keep `0.2`. |
| Background noise or chatter makes the agent stop mid-reply, or hear words nobody said | Turn on the [voice-focus skill](../voice-focus/SKILL.md) first. If it still happens, raise `vad_threshold` to `0.3`, then `0.4`. |
| Quiet or distant speakers aren't heard | Lower `vad_threshold` to `0.15`. |
| Coughs or "uh-huh"s cut the agent off | Keep `resume_false_interruption` on (it is), and raise `min_duration` (below). |
| Interruptions feel slow | Lower `min_duration` (below), or add Silero (below). The STT's `interruption_delay` is already `0`. |

Higher thresholds miss soft speech; lower ones react to noise. Move in steps of about 0.1 and test with real audio from the target environment.

## Faster barge-in with Silero

LiveKit's Silero VAD runs locally and can spot the start of speech a little sooner than the STT's `SpeechStarted`, at the cost of reacting to noise. Only add it if interruptions feel slow:

```python
from livekit.plugins import silero  # uv add livekit-plugins-silero

vad=silero.VAD.load(activation_threshold=0.2),  # in place of vad=None
```

Silero defaults to `0.5`; set `activation_threshold` equal to the STT's `vad_threshold`, or the two disagree on what counts as speech.

## Interruption settings

In `TurnHandlingOptions(interruption={...})`:

| Key | Default | Effect |
|---|---|---|
| `resume_false_interruption` | `True` | A noise that pauses the agent, with no words after it, lets the agent carry on |
| `false_interruption_timeout` | `2.0` s | Silence after a pause before it counts as a false interruption |
| `min_duration` | `0.5` s | Speech shorter than this doesn't interrupt; raise to `0.8` for noisy places |
| `min_words` | `0` | Words needed to interrupt; `2` ignores single-word backchannels |
| `enabled` | `True` | `False` makes the agent impossible to interrupt |

On LiveKit Cloud and in `lk agent dev`, LiveKit's [adaptive interruption handling](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/) also tells real interruptions from backchannels; console mode doesn't have it.

`interruption_delay` on `assemblyai.STT(...)` sets how soon the first partial transcript arrives (0 to 1000 ms; the server adds 256 ms). STT 3.7 Realtime Agent uses `0` in every mode, for the fastest barge-in; raise it (to `500`, say) for more confident first partials in noise.

For a message that must be heard in full, such as a legal disclosure: `self.session.say(text, allow_interruptions=False)`.

## Check it

Run `lk agent console` with the noise the agent will face (play a recording of it if needed). Talk over the agent, cough, say "uh-huh", and stay silent while the noise plays. The agent should stop for real interruptions only.
