# Vaidya Care

Flask app for Ayurvedic practitioner patient management. See `PLAN.md` for the full plan.

## LLM API key

The AI chat uses the Anthropic API (model `claude-sonnet-5-5`). The key is optional: if `ANTHROPIC_API_KEY` is not set, the chat endpoint returns a 503 "not configured" error and the rest of the app works.

The key is the shared secret `Demo-Apps-Share-API-Key` in Azure Key Vault `kv-demo-apps-shared` (subscription "Demo Apps"). Fetch it with:

```
az keyvault secret show --vault-name kv-demo-apps-shared --name Demo-Apps-Share-API-Key --subscription "Demo Apps" --query value -o tsv
```

Set the result as `ANTHROPIC_API_KEY` in your `.env` (see `.env.example`).
