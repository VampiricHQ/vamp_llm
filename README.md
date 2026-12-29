# vamp_llm

A small Blood 0.0.24 chat client for [Ollama's chat API](https://docs.ollama.com/api/chat). It supports the [RubyLLM chat workflow](https://rubyllm.com/chat/) of system instructions and successive user and assistant turns. Your application supplies the history on every call and decides which turns to retain. The adapter returns one plain-text assistant message. It has no global conversation state.

**Use synthetic data for evaluation.** A loopback endpoint can still route prompts to [Ollama Cloud](https://docs.ollama.com/api/introduction). Use a trusted, local-only daemon with an already installed model. [Disable cloud features](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features) on the daemon with `OLLAMA_NO_CLOUD=1`, restart it and confirm the setting in its logs. Pick the model in server-side configuration. The client rejects model names containing `cloud` and responses declaring an upstream model or host. Aliases can obscure remote routing, and a response check happens after the prompt has been sent.

## Install

From a generated Vampiric app, use the tagged package.

```sh
blood pkg add github:maplepreneur/vamp_llm@v0.0.1 --caps Clock,Fs,Net,Process,Random,Scheduler
vamp check
vamp test
```

For a local copy, put `package.blood` and `chat.blood` in `vendor/vamp_llm/`, add `"vendor/vamp_llm"` to the app's workspace members and retain the generated HTTP grants. Use `blood pkg add ./vendor/vamp_llm --caps Clock,Fs,Net,Process,Random,Scheduler` in place of the Git command.

## Exercise one turn offline

In a test in your app's namespace, provide the HTTP stub. The name `orchard:2b` and reply below are fictional.

```blood
test "a follow-up sends only this conversation" {
    provide { http.Client.Stub(.{}) } {
        http.ClientStubCtrl.on_post("/api/chat", 200,
            r#"{"model":"orchard:2b","message":{"role":"assistant","content":"A pear."},"done":true,"done_reason":"stop"}"#)
        let answer = vamp_llm.chat("orchard:2b", [
            .{ role: .System, content: "Answer briefly." },
            .{ role: .User, content: "Pick a fruit." },
            .{ role: .Assistant, content: "An apple." },
            .{ role: .User, content: "Another?" },
        ])?
        assert answer.role == .Assistant && answer.content == "A pear."
        assert http.ClientStubCtrl.request_count() == 1
    }
}
```

## Connect an evaluation worker

Call `vamp_llm.loopback_chat(model, messages)` from a worker with `std.sys.Net`, `std.sys.Clock`, `std.sys.Poll`, `std.sys.Random` and `std.sys.TlsRoots`. This wrapper scopes `http.LiteralLookup` and a single-hop `http.ClientFetch` to the fixed `http://127.0.0.1:11434/api/chat` request. Other HTTP clients keep their existing transport settings. The default `http.Client.Live` disallows cleartext requests and private IPs. Use `vamp_llm.chat` directly with an injected stub for tests.

- Supply a simple ASCII model name with an optional tag, up to 128 bytes. The returned model must match exactly. Use an explicit tag if your daemon normalizes names.
- Start with an optional system message. Alternate user and assistant messages and finish with a user message. The package accepts up to 32 messages of 16 KiB each. The encoded request must fit in 64 KiB.
- The client sets `stream: false`, a two-second connection limit, a 55-second response header limit, a five-second idle limit and a 60-second total limit. The response must fit in 256 KiB. Assistant text is capped at 16 KiB.
- Handle `ChatError` in the caller. Invalid history and invalid model selectors fail before sending. Transport failures, timeouts, unavailable services, rejected requests, incomplete answers and malformed responses carry no raw prompt or provider text. No automatic retry, redirect, model download, credential lookup or tool execution occurs.
- Keep every conversation scoped to the authorized tenant and user. Render returned content as untrusted text. The package handles no storage, streaming, media, tools, inference hosting or provider switching.

Run `blood check`, `blood lint` and `blood test` here. Tests use HTTP stubs only. They require no running daemon or model and provide no live inference measurements.
