<p align="center">
  <img src="https://raw.githubusercontent.com/exotic-router/.github/main/profile/logo.svg" width="88" alt="ExoticRouter">
</p>
<h1 align="center">ExoticRouter</h1>
<p align="center"><b>One API for every LLM.</b><br>Hundreds of models behind one key, in the OpenAI, Anthropic and Gemini formats your SDK already speaks. Prepaid, no subscription.</p>
<p align="center">
  <a href="https://exoticrouter.com">Website</a> ·
  <a href="https://exoticrouter.com/models/">Models</a> ·
  <a href="https://exoticrouter.com/docs/">Docs</a> ·
  <a href="https://exoticrouter.com/docs/quickstart/">Quickstart</a>
</p>

```bash
curl https://api.exoticrouter.com/v1/chat/completions \
  -H "Authorization: Bearer $EXOTIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "anthropic/claude-sonnet-5-5", "messages": [{"role": "user", "content": "Hello"}]}'
```

Works with coding agents, editors, chat apps and SDKs: see the [integrations](https://exoticrouter.com/docs/integrations/).
