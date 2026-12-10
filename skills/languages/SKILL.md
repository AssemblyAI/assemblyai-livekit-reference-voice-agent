---
name: languages
description: Make the agent understand and speak languages other than English (Spanish, German, French, Japanese, Hindi, Arabic and 19 more), or several at once, by setting STT 3.7 Realtime Agent's language_codes, the TTS language and voice, and the instructions together. Use when users will speak a language other than English, switch between languages, or when the agent should reply in another language.
---

# Languages

Three parts of the agent each need to know the language. Change them together in `src/agent.py`.

## Ask

- Which languages will users speak? One, or a mix (for example English and Spanish)?
- Which language should the agent reply in? The user's, or always one?

## 1. Speech-to-text

STT 3.7 Realtime Agent recognizes many languages and switches between them on its own, with no settings. When you know which to expect, steer it toward them for better accuracy on short or ambiguous answers:

```python
assemblyai.STT(
    ...,
    language_codes=["es"],          # one language
    # language_codes=["en", "es"],  # or a mix, still switching between them
)
```

ISO 639-1 codes, up to 10. Leave it unset for anything-goes multilingual. It can change mid-call with `stt.update_options(language_codes=[...])`.

## 2. Text-to-speech

AssemblyAI-TTS-1.1 (`TTS_MODEL`) speaks 25 languages: English, Spanish, German, French, Italian, Portuguese, Afrikaans, Arabic, Cantonese, Catalan, Chinese (Mandarin), Danish, Dutch, Finnish, Hebrew, Hindi, Japanese, Korean, Norwegian, Romanian, Russian, Swedish, Turkish, Urdu and Vietnamese.

```python
tts = assemblyai.TTS(voice=TTS_VOICE, model=TTS_MODEL, language="es")  # "es" or "spanish"
```

Keep `model=TTS_MODEL`: without it the plugin uses `assemblyai-tts-1`, which speaks only the first six.

The plugin takes a code or an English name, but sends a few codes the server refuses: pass `"cantonese"` (not `yue` or `zh-HK`, which it sends as Mandarin), `"norwegian"` (not `nb`) and `"hebrew"` (not `iw`).

Any voice speaks any of the 25 languages, but sounds best in the one it was recorded in. For the best results, switch `TTS_VOICE` to a voice recorded in the agent's language: see the [tts-voice skill](../tts-voice/SKILL.md) (`&language=japanese`). Leave `language` out and the voice's own language is used; set it whenever the replies are in another language, since the TTS doesn't detect it.

In Japanese, Chinese and Cantonese, set `word_timestamps=False` on `assemblyai.TTS`: with plugin 1.9.1 and earlier, the word timings put a space after every character in the transcript and chat history.

## 3. The words

- Translate `GREETING`.
- Add to `INSTRUCTIONS` which language to reply in: "Always reply in Spanish." or "Reply in the language the user speaks."
- Write `prompt` (if set) in the expected language.

## Mixed-language calls

STT 3.7 Realtime Agent follows a user who switches languages mid-call. The TTS speaks one language per connection, so for an agent that replies in the user's language, prefer a voice recorded in the main language and tell the user that the reply language is fixed per call unless they want to build switching.

## Check it

Run `lk agent console` and speak the language. Check the transcript in the console and listen to the reply. Add a test in `tests/test_agent.py` with a user line in that language, judging that the reply is in the right language.
