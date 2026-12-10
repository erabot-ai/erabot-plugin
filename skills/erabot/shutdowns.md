# Model shutdown dates

Checked 2026-12-10 against the providers' own pages: [OpenAI](https://developers.openai.com/api/docs/deprecations), [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Google](https://aistudio.google.com/docs/deprecations).

How to use this list:

- Match model IDs exactly (strip a provider prefix such as `models/`, `openai/`, `anthropic/` or `gemini/` first). For a dated snapshot that isn't listed, say it probably follows its alias and to check the provider's page. If a model isn't listed, don't guess its status.
- The dates are for each provider's own API. Amazon Bedrock, Vertex AI and Azure set their own dates (for example, Claude Sonnet 4.5 is still served as deprecated on Bedrock).
- **shut down**: calls fail today. **shuts down**: calls fail from that date. **rerouted**: calls still work but are answered by the named model, so quality and cost can change with no error.
- OpenAI fine-tunes follow their base model's date, and no organization can start a new self-serve fine-tuning job from 2026-12-15.
- If today is more than 60 days after 2026-12-10, say this list may be out of date and link the pages.

## Shutting down or rerouted

| Provider | Model IDs | Status | Date | Replacement the provider names |
|---|---|---|---|---|
| Google | `gemini-embedding-2-preview` | rerouted | since 2026-11-06 | gemini-embedding-2 |
| Google | `gemini-2.5-pro` | rerouted | since 2026-12-01 | gemini-3.8-flash |
| Google | `gemini-2.5-flash` | rerouted | since 2026-12-01 | gemini-3.5-flash-lite |
| Google | `gemini-omni-1.1-flash` | rerouted | since 2026-12-03 | gemini-omni-1.2-flash |
| Google | `gemini-3.7-flash` | rerouted | now | gemini-3.8-flash |
| Google | `gemini-3.5-flash` | rerouted | now | gemini-3.6-flash |
| OpenAI | `gpt-5`, `gpt-5-2025-08-07` | shuts down | 2026-12-11 | gpt-6.2-sol |
| OpenAI | `gpt-5-mini`, `gpt-5-mini-2025-08-07` | shuts down | 2026-12-11 | gpt-6.1-terra |
| OpenAI | `gpt-5-nano`, `gpt-5-nano-2025-08-07` | shuts down | 2026-12-11 | gpt-6-luna |
| OpenAI | `gpt-5-pro`, `gpt-5-pro-2025-10-06` | shuts down | 2026-12-11 | gpt-6.2-sol (reasoning.mode: pro) in the Responses API |
| OpenAI | `o3`, `o3-2025-04-16` | shuts down | 2026-12-11 | gpt-6.2-sol |
| OpenAI | `o3-pro`, `o3-pro-2025-06-10` | shuts down | 2026-12-11 | gpt-6.2-sol (reasoning.mode: pro) in the Responses API |
| Google | `gemini-4-argon` | rerouted | from 2026-12-15 | gemini-4-carbon |
| Google | `lyria-realtime-exp` | shuts down | 2026-12-15 | none named |
| Google | `gemini-3.1-flash-tts-preview` | shuts down | 2026-12-18 | gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts |
| Google | `gemini-2.5-flash-preview-tts` | shuts down | 2026-12-18 | gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts |
| Google | `gemini-2.5-pro-preview-tts` | shuts down | 2026-12-18 | gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts |
| OpenAI | `tts-1` | shuts down | 2027-01-06 | gpt-realtime-2.1-mini |
| OpenAI | `tts-1-hd` | shuts down | 2027-01-06 | gpt-realtime-2.1-mini |
| OpenAI | `gpt-4o-mini-tts`, `gpt-4o-mini-tts-2025-03-20`, `gpt-4o-mini-tts-2025-12-15` | shuts down | 2027-01-06 | gpt-realtime-2.1-mini |
| OpenAI | `gpt-4o`, `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20` | shuts down | 2027-01-14 | gpt-6-luna |
| OpenAI | `gpt-4o-mini`, `gpt-4o-mini-2024-07-18` | shuts down | 2027-01-14 | gpt-6-luna |
| OpenAI | `gpt-4.1`, `gpt-4.1-2025-04-14` | shuts down | 2027-01-14 | gpt-6-luna |
| OpenAI | `gpt-4.1-mini`, `gpt-4.1-mini-2025-04-14` | shuts down | 2027-01-14 | gpt-6-luna |
| OpenAI | `gpt-realtime`, `gpt-realtime-2025-08-28` | shuts down | 2027-01-20 | gpt-realtime-2.1 |
| OpenAI | `gpt-audio`, `gpt-audio-2025-08-28` | shuts down | 2027-01-20 | gpt-audio-1.5 |
| OpenAI | `gpt-4o-audio` | shuts down | 2027-01-20 | gpt-audio-1.5 |
| OpenAI | `gpt-4o-realtime` | shuts down | 2027-01-20 | gpt-realtime-2.1 |
| OpenAI | `gpt-realtime-mini`, `gpt-realtime-mini-2025-12-15` | shuts down | 2027-01-20 | gpt-realtime-2.1-mini |
| OpenAI | `gpt-audio-mini`, `gpt-audio-mini-2025-12-15` | shuts down | 2027-01-20 | gpt-audio-1.5 |
| OpenAI | `gpt-4o-mini-realtime` | shuts down | 2027-01-20 | gpt-realtime-2.1-mini |
| OpenAI | `gpt-4o-mini-audio` | shuts down | 2027-01-20 | gpt-audio-1.5 |
| OpenAI | `gpt-4o-mini-transcribe-2025-03-20` | shuts down | 2027-01-20 | gpt-4o-mini-transcribe-2025-12-15 |
| Anthropic | `claude-opus-4-5-20251101`, `claude-opus-4-5` | shuts down | 2027-01-22 | claude-opus-5-5 |
| OpenAI | `gpt-5.5-cyber-preview` | shuts down | 2027-02-01 | The most capable cyber model available to you. |
| OpenAI | `gpt-image-2`, `gpt-image-2-2026-04-21` | shuts down | 2027-02-10 | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| OpenAI | `whisper-1` | shuts down | 2027-02-26 | gpt-live-transcribe or gpt-transcribe |
| OpenAI | `gpt-4o-transcribe` | shuts down | 2027-02-26 | gpt-live-transcribe or gpt-transcribe |
| OpenAI | `gpt-4o-mini-transcribe`, `gpt-4o-mini-transcribe-2025-12-15` | shuts down | 2027-02-26 | gpt-live-transcribe or gpt-transcribe |
| OpenAI | `gpt-4o-transcribe-diarize` | shuts down | 2027-02-26 | gpt-live-transcribe or gpt-transcribe |
| Google | `gemini-2.5-flash-image` | shuts down | 2027-03-15 | gemini-3.1-flash-lite-image |
| Google | `gemini-2.5-flash-native-audio-preview-12-2025` | shuts down | 2027-03-31 | gemini-4-live |
| OpenAI | `gpt-5.3-codex` | shuts down | 2027-04-01 | gpt-6.2-sol |
| OpenAI | `gpt-5.4-nano`, `gpt-5.4-nano-2026-03-17` | shuts down | 2027-04-01 | gpt-6-luna |
| OpenAI | `gpt-5.1`, `gpt-5.1-2025-11-13` | shuts down | 2027-04-01 | gpt-6.2-sol |
| Google | `gemini-3.1-flash-lite` | shuts down | 2027-05-07 | gemini-3.5-flash-lite |
| OpenAI | `gpt-realtime-2` | shuts down | 2027-06-01 | gpt-realtime-2.1 |
| OpenAI | `gpt-live-1` | shuts down | 2027-06-01 | gpt-live-1.1 |
| Google | `gemini-embedding-001` | shuts down | 2028-05-14 | gemini-embedding-2 |

## Already shut down (newest first)

| Provider | Model IDs | Date | Replacement the provider names |
|---|---|---|---|
| OpenAI | `gpt-image-1-mini` | 2026-12-01 | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| OpenAI | `gpt-image-1.5`, `gpt-image-1.5-2025-12-16` | 2026-12-01 | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| OpenAI | `chatgpt-image-latest` | 2026-12-01 | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| Anthropic | `claude-sonnet-4-5-20250929`, `claude-sonnet-4-5` | 2026-11-30 | claude-sonnet-5-5 |
| OpenAI | `gpt-3.5-turbo-0125`, `gpt-3.5-turbo`, `gpt-3.5-turbo-completions` | 2026-10-23 | gpt-5.6-terra |
| OpenAI | `gpt-4-0613`, `gpt-4`, `gpt-4-0613-completions`, `gpt-4-completions` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `gpt-4-1106-preview` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `gpt-4-turbo`, `gpt-4-turbo-2024-04-09`, `gpt-4-turbo-completions` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `gpt-4.1-nano`, `gpt-4.1-nano-2025-04-14` | 2026-10-23 | gpt-5.6-luna |
| OpenAI | `gpt-4o-2024-05-13` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `gpt-image-1` | 2026-10-23 | gpt-image-2.5-sunburst or gpt-image-2.5-flare |
| OpenAI | `o1-2024-12-17`, `o1` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `o1-pro-2025-03-19`, `o1-pro` | 2026-10-23 | gpt-5.6-sol (reasoning.mode: pro) |
| OpenAI | `o3-mini-2025-01-31`, `o3-mini` | 2026-10-23 | gpt-5.6-sol |
| OpenAI | `ft-o4-mini-2025-04-16` | 2026-10-23 | gpt-5.6-terra |
| OpenAI | `o4-mini-2025-04-16`, `o4-mini` | 2026-10-23 | gpt-5.6-terra |
| Google | `deep-research-pro-preview-12-2025` | 2026-10-23 | deep-research-preview-04-2026 |
| Google | `veo-3.1-lite-generate-preview` | 2026-10-22 | gemini-omni-1.2-flash |
| Google | `veo-3.1-generate-preview` | 2026-10-22 | gemini-omni-1.2-flash |
| Google | `veo-3.1-fast-generate-preview` | 2026-10-22 | gemini-omni-1.2-flash |
| Google | `gemini-omni-flash-preview` | 2026-10-22 | gemini-omni-1.2-flash |
| Google | `antigravity-preview-05-2026` | 2026-10-05 | antigravity-preview-09-2026 |
| OpenAI | `gpt-5.4-cyber` | 2026-10-01 | The most capable cyber model available to you. |
| OpenAI | `gpt-3.5-turbo-instruct` | 2026-09-28 | gpt-5.6-terra |
| OpenAI | `babbage-002` | 2026-09-28 | gpt-5.6-terra |
| OpenAI | `davinci-002` | 2026-09-28 | gpt-5.6-terra |
| OpenAI | `gpt-3.5-turbo-1106` | 2026-09-28 | gpt-5.6-terra |
| OpenAI | `sora-2` | 2026-09-24 | No one-to-one replacement |
| OpenAI | `sora-2-pro` | 2026-09-24 | No one-to-one replacement |
| OpenAI | `sora-2-2025-10-06` | 2026-09-24 | No one-to-one replacement |
| OpenAI | `sora-2-2025-12-08` | 2026-09-24 | No one-to-one replacement |
| OpenAI | `sora-2-pro-2025-10-06` | 2026-09-24 | No one-to-one replacement |
| Google | `gemini-robotics-er-1.6-preview` | 2026-08-31 | gemini-robotics-er-2-preview |
| Google | `imagen-4.0-generate-001` | 2026-08-17 | gemini-nano-banana-3 |
| Google | `imagen-4.0-ultra-generate-001` | 2026-08-17 | gemini-nano-banana-3 |
| Google | `imagen-4.0-fast-generate-001` | 2026-08-17 | gemini-nano-banana-3 |
| OpenAI | `gpt-5.2-chat-latest` | 2026-08-10 | gpt-5.6-sol |
| OpenAI | `gpt-5.3-chat-latest` | 2026-08-10 | gpt-5.6-sol |
| Anthropic | `claude-opus-4-1-20250805`, `claude-opus-4-1` | 2026-08-05 | claude-opus-4-8 |
| Google | `gemini-2.5-computer-use-preview-10-2025` | 2026-07-28 | gemini-3.8-flash |
| OpenAI | `computer-use-preview-2025-03-11`, `computer-use-preview` | 2026-07-23 | gpt-5.6-terra |
| OpenAI | `gpt-4o-mini-search-preview-2025-03-11` | 2026-07-23 | gpt-5.6-terra |
| OpenAI | `gpt-4o-search-preview-2025-03-11` | 2026-07-23 | gpt-5.6-terra |
| OpenAI | `gpt-5-chat-latest` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5-codex` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5.1-chat-latest` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5.1-codex` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5.1-codex-max` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5.1-codex-mini` | 2026-07-23 | gpt-5.6-terra |
| OpenAI | `gpt-audio-mini-2025-10-06` | 2026-07-23 | gpt-audio-1.5 |
| OpenAI | `gpt-realtime-mini-2025-10-06` | 2026-07-23 | gpt-realtime-2.1-mini |
| OpenAI | `o3-deep-research-2025-06-26`, `o3-deep-research` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `o4-mini-deep-research-2025-06-26`, `o4-mini-deep-research` | 2026-07-23 | gpt-5.6-sol |
| OpenAI | `gpt-5.2-codex` | 2026-07-23 | gpt-5.6-sol |
| Google | `veo-3.0-generate-001` | 2026-06-30 | gemini-omni-1.2-flash or the GA models on the [Gemini Enterprise Agent Platform] |
| Google | `veo-3.0-fast-generate-001` | 2026-06-30 | gemini-omni-1.2-flash or the GA models on the [Gemini Enterprise Agent Platform] |
| Google | `veo-2.0-generate-001` | 2026-06-30 | gemini-omni-1.2-flash or the GA models on the [Gemini Enterprise Agent Platform] |
| Google | `gemini-3.1-flash-image-preview` | 2026-06-25 | gemini-nano-banana-3 |
| Google | `gemini-3-pro-image-preview` | 2026-06-25 | gemini-3-pro-image |
| Anthropic | `claude-sonnet-4-20250514`, `claude-sonnet-4` | 2026-06-15 | claude-sonnet-5-5 |
| Anthropic | `claude-opus-4-20250514`, `claude-opus-4` | 2026-06-15 | claude-opus-4-8 |
| Google | `gemini-2.0-flash` | 2026-06-01 | gemini-3.6-flash |
| Google | `gemini-2.0-flash-001` | 2026-06-01 | gemini-3.6-flash |
| Google | `gemini-2.0-flash-lite` | 2026-06-01 | gemini-3.1-flash-lite |
| Google | `gemini-2.0-flash-lite-001` | 2026-06-01 | gemini-3.1-flash-lite |
| Google | `gemini-3.1-flash-lite-preview` | 2026-05-25 | gemini-3.1-flash-lite |
| OpenAI | `dall-e-2` | 2026-05-12 | see OpenAI's image generation guide |
| OpenAI | `dall-e-3` | 2026-05-12 | see OpenAI's image generation guide |
| OpenAI | `gpt-4o-realtime-preview` | 2026-05-07 | gpt-realtime-1.5 |
| OpenAI | `gpt-4o-realtime-preview-2025-06-03` | 2026-05-07 | gpt-realtime-1.5 |
| OpenAI | `gpt-4o-realtime-preview-2024-12-17` | 2026-05-07 | gpt-realtime-1.5 |
| OpenAI | `gpt-4o-mini-realtime-preview` | 2026-05-07 | gpt-realtime-mini |
| OpenAI | `gpt-4o-audio-preview` | 2026-05-07 | gpt-audio-1.5 |
| OpenAI | `gpt-4o-mini-audio-preview` | 2026-05-07 | gpt-audio-mini |
| Google | `gemini-robotics-er-1.5-preview` | 2026-04-30 | gemini-robotics-er-2-preview |
| Anthropic | `claude-3-haiku-20240307`, `claude-3-haiku`, `claude-3-haiku-latest` | 2026-04-20 | claude-haiku-4-5-20251001 |
| Google | `gemini-2.5-flash-lite-preview-09-2025` | 2026-03-31 | gemini-3.1-flash-lite |
| OpenAI | `gpt-4-0314` | 2026-03-26 | gpt-5, or gpt-4.1 for latency-sensitive tasks that don’t require reasoning |
| OpenAI | `gpt-4-0125-preview`, `gpt-4-turbo-preview`, `gpt-4-turbo-preview-completions` | 2026-03-26 | gpt-5, or gpt-4.1 for latency-sensitive tasks that don’t require reasoning |
| Google | `gemini-3-pro-preview` | 2026-03-09 | gemini-3.1-pro-preview |
| Anthropic | `claude-3-5-haiku-20241022`, `claude-3-5-haiku`, `claude-3-5-haiku-latest` | 2026-02-19 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-3-7-sonnet-20250219`, `claude-3-7-sonnet`, `claude-3-7-sonnet-latest` | 2026-02-19 | claude-sonnet-5-5 |
| OpenAI | `chatgpt-4o-latest` | 2026-02-17 | gpt-5.1-chat-latest |
| Google | `gemini-2.5-flash-preview-09-2025` | 2026-02-17 | gemini-3.5-flash-lite |
| Google | `imagen-4.0-generate-preview-06-06` | 2026-02-17 | gemini-nano-banana-3 |
| Google | `imagen-4.0-ultra-generate-preview-06-06` | 2026-02-17 | gemini-nano-banana-3 |
| OpenAI | `codex-mini-latest` | 2026-02-12 | gpt-5-codex-mini |
| Google | `gemini-2.5-flash-image-preview` | 2026-01-15 | gemini-nano-banana-3 |
| Google | `text-embedding-004` | 2026-01-14 | gemini-embedding-2 |
| Anthropic | `claude-3-opus-20240229`, `claude-3-opus`, `claude-3-opus-latest` | 2026-01-05 | claude-opus-4-8 |
| Google | `gemini-2.0-flash-lite-preview` | 2025-12-09 | gemini-3.1-flash-lite |
| Google | `gemini-2.0-flash-lite-preview-02-05` | 2025-12-09 | gemini-3.1-flash-lite |
| Google | `gemini-live-2.5-flash-preview` | 2025-12-09 | gemini-4-live |
| Google | `gemini-2.0-flash-live-001` | 2025-12-09 | gemini-4-live |
| Google | `gemini-2.5-pro-preview-03-25` | 2025-12-02 | gemini-3.8-flash |
| Google | `gemini-2.5-pro-preview-05-06` | 2025-12-02 | gemini-3.8-flash |
| Google | `gemini-2.5-pro-preview-06-05` | 2025-12-02 | gemini-3.8-flash |
| Google | `gemini-2.5-flash-preview-05-20` | 2025-11-18 | gemini-3.6-flash |
| Google | `gemini-2.0-flash-preview-image-generation` | 2025-11-14 | gemini-nano-banana-3 |
| Google | `veo-3.0-generate-preview` | 2025-11-12 | gemini-omni-1.2-flash |
| Google | `veo-3.0-fast-generate-preview` | 2025-11-12 | gemini-omni-1.2-flash |
| Google | `imagen-3.0-generate-002` | 2025-11-10 | gemini-nano-banana-3 |
| Google | `embedding-001` | 2025-10-30 | gemini-embedding-2 |
| Google | `embedding-gecko-001` | 2025-10-30 | gemini-embedding-2 |
| Google | `gemini-embedding-exp` | 2025-10-30 | gemini-embedding-2 |
| Google | `gemini-embedding-exp-03-07` | 2025-10-30 | gemini-embedding-2 |
| Anthropic | `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet`, `claude-3-5-sonnet-latest` | 2025-10-28 | claude-sonnet-5-5 |
| Anthropic | `claude-3-5-sonnet-20241022`, `claude-3-5-sonnet`, `claude-3-5-sonnet-latest` | 2025-10-28 | claude-sonnet-5-5 |
| OpenAI | `text-moderation-007` | 2025-10-27 | omni-moderation |
| OpenAI | `text-moderation-stable` | 2025-10-27 | omni-moderation |
| OpenAI | `text-moderation-latest` | 2025-10-27 | omni-moderation |
| OpenAI | `o1-mini` | 2025-10-27 | o4-mini |
| OpenAI | `gpt-4o-realtime-preview-2024-10-01` | 2025-10-10 | gpt-realtime-1.5 |
| OpenAI | `gpt-4o-audio-preview-2024-10-01` | 2025-10-10 | gpt-audio-1.5 |
| OpenAI | `o1-preview` | 2025-07-28 | o3 |
| Anthropic | `claude-2.0` | 2025-07-21 | claude-opus-4-8 |
| Anthropic | `claude-2.1` | 2025-07-21 | claude-opus-4-8 |
| Anthropic | `claude-3-sonnet-20240229`, `claude-3-sonnet`, `claude-3-sonnet-latest` | 2025-07-21 | claude-sonnet-5-5 |
| OpenAI | `gpt-4.5-preview` | 2025-07-14 | gpt-4.1 |
| OpenAI | `gpt-4-32k` | 2025-06-06 | gpt-4o |
| OpenAI | `gpt-4-32k-0613` | 2025-06-06 | gpt-4o |
| OpenAI | `gpt-4-32k-0314` | 2025-06-06 | gpt-4o |
| OpenAI | `gpt-4-vision-preview` | 2024-12-06 | gpt-4o |
| OpenAI | `gpt-4-1106-vision-preview` | 2024-12-06 | gpt-4o |
| Anthropic | `claude-1.0` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-1.1` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-1.2` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-1.3` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-instant-1.0` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-instant-1.1` | 2024-11-06 | claude-haiku-4-5-20251001 |
| Anthropic | `claude-instant-1.2` | 2024-11-06 | claude-haiku-4-5-20251001 |
| OpenAI | `gpt-3.5-turbo-0613` | 2024-09-13 | gpt-3.5-turbo |
| OpenAI | `gpt-3.5-turbo-16k-0613` | 2024-09-13 | gpt-3.5-turbo |
| OpenAI | `gpt-3.5-turbo-0301` | 2024-09-13 | gpt-3.5-turbo |
| OpenAI | `text-ada-001` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-babbage-001` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-curie-001` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-davinci-001` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-davinci-002` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-davinci-003` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `ada` | 2024-01-04 | babbage-002 |
| OpenAI | `babbage` | 2024-01-04 | babbage-002 |
| OpenAI | `curie` | 2024-01-04 | davinci-002 |
| OpenAI | `davinci` | 2024-01-04 | davinci-002 |
| OpenAI | `code-davinci-002` | 2024-01-04 | gpt-3.5-turbo-instruct |
| OpenAI | `text-davinci-edit-001` | 2024-01-04 | gpt-4o |
| OpenAI | `code-davinci-edit-001` | 2024-01-04 | gpt-4o |
| OpenAI | `text-similarity-ada-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-ada-doc-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-ada-query-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `code-search-ada-code-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `code-search-ada-text-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-similarity-babbage-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-babbage-doc-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-babbage-query-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `code-search-babbage-code-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `code-search-babbage-text-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-similarity-curie-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-curie-doc-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-curie-query-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-similarity-davinci-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-davinci-doc-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `text-search-davinci-query-001` | 2024-01-04 | text-embedding-3-small |
| OpenAI | `code-davinci-002` | 2023-03-23 | gpt-4o |
| OpenAI | `code-davinci-001` | 2023-03-23 | gpt-4o |
| OpenAI | `code-cushman-002` | 2023-03-23 | gpt-4o |
| OpenAI | `code-cushman-001` | 2023-03-23 | gpt-4o |
