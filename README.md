# vamp_llm

Draft a support reply, summarize a ticket or answer a question inside a Vampiric app. Pass a model and a conversation to `vamp_llm.chat_with` and get one plain-text assistant message back. Your app chooses the provider, supplies its own key and decides which turns to keep. The extension runs on Blood 0.0.30 (`v0.0.3`). For Blood 0.0.24 apps, pin `v0.0.2`.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Configure a model and endpoint in your service. Supply a secret for hosted requests or configure a local Ollama daemon yourself.

In a generated Vampiric app, preview the changes and add the service.

```sh
vamp add llm --dry-run --json
vamp add llm
vamp check
vamp test
```

This creates `app/services/vamp_llm.blood`. To install the package alone, use `blood pkg add github:VampiricHQ/vamp_llm@v0.0.3 --caps Clock,Fs,Net,Process,Random,Scheduler`.

For a local checkout, copy `package.blood`, `chat.blood` and `providers.blood` into `vendor/vamp_llm/`. Add `"vendor/vamp_llm"` to your workspace members, retain the generated HTTP grants and run `blood pkg add ./vendor/vamp_llm --caps Clock,Fs,Net,Process,Random,Scheduler`.

## Draft a support reply

Put this function and test under your app's namespace. The test uses a fictional provider, a dummy key and an HTTP stub. Run it with `vamp test` without sending anything to a provider.

```blood
priv fn draft_reply(provider: vamp_llm.Provider, api_key: str, ticket: str) -> str
    needs { http.Client } fails { vamp_llm.ChatError } {
    let reply = vamp_llm.chat_with(provider, api_key, [
        .{ role: .System, content: "Draft a short reply. Ask for any missing details." },
        .{ role: .User, content: ticket.clone() },
    ])?
    reply.content
}

test "support agents can review the draft before sending" {
    provide { http.Client.Stub(.{}) } {
        let provider = vamp_llm.Provider {
            protocol: .OpenAI,
            endpoint: "https://api.example.invalid/v1/chat/completions",
            model: "demo",
        }
        http.ClientStubCtrl.on_post("/v1/chat/completions", 200,
            r#"{"choices":[{"message":{"role":"assistant","content":"Which browser are you using?"},"finish_reason":"stop"}]}"#)
        let draft = draft_reply(provider, "fictional-key", "The sign-in page is blank.")?
        assert draft == "Which browser are you using?"
        assert http.ClientStubCtrl.request_count() == 1
    }
}
```

For a live call, use your server's single-hop `http.Client.Live` with its default TLS and private-address checks. Load the key from your app's server-side secret store. Replace the example endpoint and model with values from the same provider account. Only the ticket text should come from the user. The configured host receives the key and every supplied message.

| Provider | Protocol | Full HTTPS endpoint | Request |
| --- | --- | --- | --- |
| [OpenAI Chat Completions](https://developers.openai.com/api/reference/resources/chat) | `.OpenAI` | `https://api.openai.com/v1/chat/completions` | Bearer token and a `messages` array |
| Compatible server or gateway | `.OpenAI` | Your gateway's full Chat Completions URL | Same format, including the optional system role |
| [Anthropic Messages](https://platform.claude.com/docs/en/api/messages/create) | `.Anthropic` | `https://api.anthropic.com/v1/messages` | `x-api-key`, API version `2023-06-01`, optional top-level `system` and `max_tokens: 1024` |

Use a model that supports the selected format. The OpenAI adapter expects one choice with a `stop` finish reason. The Anthropic adapter joins text blocks in order and expects `end_turn`. A provider may return a different model identifier for a pinned version or alias. Streaming, tools, media, embeddings and the OpenAI Responses API are outside these adapters.

## Add a different API

Implement `vamp_llm.Adapter` in your app for a different header-authenticated JSON POST API. [The working Orchard example](adapter_tests.blood) maps one user turn to a fictional provider's question field.

- `credentials` builds validated `http.ClientHeaders` from the key.
- `encode_request` converts the model and validated conversation into the provider's JSON body.
- `decode_reply` checks a successful response for completeness and returns only assistant text.

Call `vamp_llm.chat_using(adapter, endpoint, model, api_key, messages)`. Your adapter uses the same input checks, HTTP limits and error handling as the built-in protocols.

## Run Ollama locally

Use `vamp_llm.loopback_chat(model, messages)` from a worker with `std.sys.Net`, `std.sys.Clock`, `std.sys.Poll`, `std.sys.Random` and `std.sys.TlsRoots`. This wrapper enables cleartext and private addresses only for [Ollama's chat API](https://docs.ollama.com/api/chat) at `http://127.0.0.1:11434/api/chat` and disables TLS with `tls.Disabled`. For offline tests call `vamp_llm.chat(model, messages)` with an HTTP stub. Neither function sends an API key.

Use synthetic data for evaluation. A loopback daemon can still route prompts to [Ollama Cloud](https://docs.ollama.com/api/introduction). [Disable cloud features](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features) with `OLLAMA_NO_CLOUD=1`, restart the daemon and confirm the setting in its logs. Choose an installed model using a simple ASCII name and optional tag up to 128 bytes. The returned model must match exactly. The adapter rejects names containing `cloud` and replies that declare an upstream model or host. Aliases can obscure remote routing and the response check happens after the prompt is sent.

## Limits and failures

- Start with an optional system message. Alternate user and assistant turns, ending with a user message. To continue the chat, append the returned assistant message and the next user message. Keep each history scoped to its authorized user and tenant.
- Hosted endpoints require a DNS hostname and HTTPS, up to 2,048 bytes, without userinfo, query or fragment. Keys must be 1–4,096 visible ASCII bytes. Hosted model names accept up to 256 ASCII letters, digits and `.-_/:@` characters. Keep provider selection, model and credentials together in trusted server configuration.
- Each call accepts up to 32 messages of 16 KiB each, 64 KiB of encoded JSON, a 256 KiB response and 16 KiB of assistant text. Timeouts are two seconds to connect, 55 seconds for headers, five seconds idle and 60 seconds total.
- Handle `ChatError` in the caller. Invalid input fails before HTTP. Transport errors, timeouts, rejected requests, unavailable services, malformed replies and incomplete answers contain no raw prompt, key or provider text. There are no automatic retries, redirects, alternate providers or model downloads. Treat returned text as untrusted input and review drafts before sending.

Run `blood check`, `blood lint` and `blood test` here to verify the package offline. Tests require no provider account, key or running model.
