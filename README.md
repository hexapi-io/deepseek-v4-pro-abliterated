![DeepSeek V4 Pro Abliterated API cover](cover.jpg)

# DeepSeek V4 Pro Abliterated API on HEX

DeepSeek V4 Pro Abliterated API on HEX. OpenAI-compatible integration, streaming examples, and developer workflows for reviewing code.

[Get a HEX key](https://hexapi.io/app/chat) · [API docs](https://hexapi.io/docs) · [Model pricing](https://hexapi.io/pricing) · [Telegram bot](https://t.me/hexapi_app)

## Quickstart

Send the exact model ID `deepseek-v4-pro-abliterated` to the OpenAI-compatible Chat Completions endpoint. Set `HEX_API_KEY` in your shell before running the example.

```bash
curl --fail-with-body https://api.hexapi.io/v1/chat/completions \
  -H "Authorization: Bearer $HEX_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"model":"deepseek-v4-pro-abliterated","messages":[{"role":"user","content":"Review this function for edge cases and propose two tests: const average = a => a.reduce((x, y) => x + y, 0) / a.length;"}],"max_tokens":512}'
```

## Working with DeepSeek V4 Pro Abliterated

Use the exact model ID below. For project reviews, send the smallest relevant code excerpt, specify the desired output, and verify the returned test cases in your own project.

Use `"stream": true` for a server-sent event stream. Read chunks incrementally and retry with backoff if the service returns HTTP 429.

## OpenCode and model catalog

Refresh your HEX setup in the bot, then select **DeepSeek V4 Pro Abliterated** in OpenCode. See the [HEX OpenCode setup](https://github.com/hexapi-io/hex-opencode-setup) and the [Abliterated and uncensored AI model catalog](https://github.com/hexapi-io/hex-model-catalog) for related models.

HEX provides hosted API access. Use the model under the [HEX Terms](https://hexapi.io/terms).
