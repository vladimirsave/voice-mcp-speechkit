# Contributing

Thanks for looking. This is a small project, so the rules are short.

## Ground rules

- **Standard library only.** No third-party Python packages in `voice_mcp.py`.
  ffmpeg is the only external tool. If a provider truly needs an SDK, talk to us
  in an issue first.
- **The self-test stays green.** Every change keeps
  `python voice_mcp.py --selftest` passing, and new behaviour gets a check there.
- **Keys never leak.** No key value in logs, error messages, tests or commits.
  Credentials come from the user's own environment or file.
- **No network, microphone or sound in the self-test.** It must run on a CI
  machine with none of them.

## Run the self-test

```bash
# needs Python 3.9+ and ffmpeg on PATH
python voice_mcp.py --selftest
```

It checks the MCP protocol, behaviour without credentials, wake-word and
farewell parsing, and silence detection. The last line must read
`Итог: всё зелёное` ("all green"). CI runs the same command on Ubuntu, Windows
and macOS for every push and pull request.

## Add a language

Languages are a matter of configuration, not code, as long as the provider
supports them:

1. Pass `lang` (and `voice` for synthesis) to `listen`, `speak` or `converse`,
   or change `DEFAULT_LANG` / `DEFAULT_VOICE` at the top of `voice_mcp.py`.
2. The wake word and farewell phrases are in `СЛОВО_ВЫЗОВА`, `ПРОЩАНИЕ` and
   `НЕ_ПРОЩАНИЕ_ПОСЛЕ`. Adding phrases for your language is welcome — add a
   self-test check for each, including a "must **not** match" case (a word that
   contains the farewell, or a phrase where it means something else).
3. Note in your pull request which provider and voice you tested with.

## Add a speech provider

Provider interfaces (`STTProvider` / `TTSProvider`) are planned, see
[ROADMAP.md](ROADMAP.md). Until they land:

1. Open an issue naming the provider, its API, pricing model and which
   languages it is strong in.
2. Keep the provider's code in its own functions next to the SpeechKit ones:
   one function that turns raw 16 kHz mono PCM into text, one that turns text
   into raw PCM.
3. Read credentials the same way `load_env()` does — environment variables or
   the `.env` file outside the repository — and add an `.env.example` with
   empty values.
4. Add self-test checks that run **without** the provider's key: the "not
   configured" message, and that the error text never contains the key.

## Pull requests

- One topic per pull request; describe what you tested by hand (microphone,
  OS, provider).
- Small is good. A pull request that adds one language's farewell words with
  tests is a perfectly good first contribution.
- By contributing you agree your work is released under the [MIT License](LICENSE).
