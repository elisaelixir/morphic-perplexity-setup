# Build your own Perplexity-style search on a Mac

Morphic provides the search interface, Ollama runs Qwen locally, and Tavily retrieves live web results. This is a companion setup guide for the upstream [Morphic project](https://github.com/miurla/morphic). The local stack worked on my Mac after correcting the Tavily setting. The commands below consolidate the fixes from that run. The exact version and image digest from that run are unrecorded. The optional PDF workflow also worked after correcting the R2 Account ID and selecting Gemini.

## 1. Start Docker and Ollama

Install and open [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [Ollama](https://ollama.com/download/mac). Use Docker Compose 2.24.4 or newer for the override below. In Terminal, run:

```bash
docker compose version
ollama list
```

If `qwen3:8b` is missing, run `ollama pull qwen3:8b`.

## 2. Download Morphic and configure search

Get an API key from the [Tavily dashboard](https://app.tavily.com/). Then run:

```bash
cd ~
git clone https://github.com/miurla/morphic.git
cd morphic
nano .env.local
```

If you already cloned Morphic, use `cd ~/morphic` and open your existing `.env.local`. Put these settings on separate lines and substitute your actual Tavily key after the equals sign.

```dotenv
OLLAMA_BASE_URL=http://host.docker.internal:11434
TAVILY_API_KEY=tvly-replace-with-your-key
```

Save with Control+O, Return, then Control+X. Keep the real key out of screenshots and Git. If you previously copied the upstream example file, comment out its OpenAI placeholder and replace the existing Tavily line.

## 3. Start Morphic

Paste this from the regular Terminal prompt. It creates or replaces the local override file. The web app is reachable from your Mac on port 3003, and the supporting services communicate inside Docker.

```bash
(
  set -e
  cd ~/morphic
  cat > docker-compose.override.yaml <<'EOF'
services:
  morphic:
    ports: !override
      - "127.0.0.1:3003:3000"
    environment:
      SEARCH_API: tavily
      TAVILY_API_KEY: "${TAVILY_API_KEY:?Set TAVILY_API_KEY in .env.local}"
  postgres:
    ports: !reset []
  redis:
    ports: !reset []
  searxng:
    ports: !reset []
EOF
  unset TAVILY_API_KEY
  export GITHUB_REPOSITORY=miurla/morphic
  docker compose --env-file .env.local \
    -f docker-compose.yaml -f docker-compose.override.yaml up -d --no-build
  docker compose --env-file .env.local \
    -f docker-compose.yaml -f docker-compose.override.yaml ps
)
```

## 4. Verify a cited answer

Open [localhost:3003](http://localhost:3003), select `qwen3:8b` and **Quick**, and ask:

> What’s the difference between a flat white and a latte? Cite your sources.

Open a citation and check that the page supports the answer.

## Optional: PDF uploads and Library

The core Ollama + Tavily search setup works without this section. The PDF workflow tested on macOS used Cloudflare R2 for storage, Morphic’s local Better Auth account for Library, and Google Gemini for the answer. Google processes the attached document when you select Gemini. Use a public or dummy PDF for the first test.

### Create the bucket and keys

1. In [Cloudflare](https://dash.cloudflare.com/), open **Storage & databases → R2 → Overview**. Create a private **Standard** bucket named **morphic-uploads**.
2. On the **R2 Overview** page, choose **Account Details → API Tokens → Manage** and create an R2 token. Choose **Object Read & Write**, scoped to the one bucket. Copy **Access Key ID** and **Secret Access Key** from the same token. Keep the confirmation page open until you have both. [Cloudflare R2 credentials guide](https://developers.cloudflare.com/r2/get-started/s3/)
3. Copy the **Cloudflare Account ID** from R2 Overview. Use only the 32-character hexadecimal ID. If Cloudflare shows a jurisdiction-specific endpoint such as the EU or US endpoint, use the exact endpoint URL as the value of S3_ENDPOINT in your local environment file. [Endpoint details](https://developers.cloudflare.com/r2/api/tokens/)
4. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/apikey). Keep all credentials out of screenshots, recordings and Git.

### Add credentials without displaying them

In Terminal, run **bash** once so the prompt commands below work on macOS. Run each command separately. Paste the correct value only when its prompt appears, then press Return. The value stays invisible. Keep the same Terminal window open.

```bash
read -r -s -p 'R2 Access Key ID: ' r2_access_key; printf '\n'
```

```bash
read -r -s -p 'R2 Secret Access Key: ' r2_secret_key; printf '\n'
```

```bash
read -r -s -p 'Cloudflare Account ID: ' r2_account_id; printf '\n'
```

```bash
read -r -s -p 'Gemini API key: ' gemini_key; printf '\n'
```

Paste this entire block to save the credentials and restart. It keeps any existing Better Auth secret, and the configuration files contain variable references only. The separate optional override turns on local authentication while keeping the app bound to localhost through the base setup above.

```bash
(
  set -e
  cd ~/morphic
  if [[ ! "$r2_account_id" =~ ^[0-9a-fA-F]{32}$ ||
        ! "$r2_access_key" =~ ^[a-zA-Z0-9]+$ ||
        ! "$r2_secret_key" =~ ^[a-zA-Z0-9]+$ ||
        ! "$gemini_key" =~ ^[a-zA-Z0-9_-]+$ ]]; then
    echo "Check the copied credentials and the 32-character R2 Account ID."
    exit 1
  fi

  umask 077
  tmp="$(mktemp .env.local.XXXXXX)"
  trap 'rm -f "$tmp"' EXIT
  awk '!/^(R2_ACCESS_KEY_ID|R2_SECRET_ACCESS_KEY|R2_ACCOUNT_ID|R2_BUCKET_NAME|GOOGLE_GENERATIVE_AI_API_KEY)=/' \
    .env.local > "$tmp"
  printf '\nR2_ACCESS_KEY_ID=%s\nR2_SECRET_ACCESS_KEY=%s\nR2_ACCOUNT_ID=%s\nR2_BUCKET_NAME=morphic-uploads\nGOOGLE_GENERATIVE_AI_API_KEY=%s\n' \
    "$r2_access_key" "$r2_secret_key" "$r2_account_id" "$gemini_key" >> "$tmp"
  if ! grep -Eq '^BETTER_AUTH_SECRET=.+' "$tmp"; then
    printf '\nBETTER_AUTH_SECRET=%s\n' "$(openssl rand -hex 32)" >> "$tmp"
  fi
  mv "$tmp" .env.local

  cat > docker-compose.pdf.yaml <<'EOF'
services:
  morphic:
    environment:
      ENABLE_AUTH: "true"
      AUTH_PROVIDER: better-auth
      BETTER_AUTH_URL: http://localhost:3003
      R2_ACCESS_KEY_ID: "${R2_ACCESS_KEY_ID:?Missing R2 Access Key ID}"
      R2_SECRET_ACCESS_KEY: "${R2_SECRET_ACCESS_KEY:?Missing R2 Secret Access Key}"
      R2_ACCOUNT_ID: "${R2_ACCOUNT_ID:?Missing Cloudflare Account ID}"
      R2_BUCKET_NAME: "${R2_BUCKET_NAME:?Missing bucket name}"
      GOOGLE_GENERATIVE_AI_API_KEY: "${GOOGLE_GENERATIVE_AI_API_KEY:?Missing Gemini API key}"
EOF

  unset TAVILY_API_KEY R2_ACCESS_KEY_ID R2_SECRET_ACCESS_KEY R2_ACCOUNT_ID R2_BUCKET_NAME GOOGLE_GENERATIVE_AI_API_KEY
  export GITHUB_REPOSITORY=miurla/morphic SEARCH_API=tavily
  docker compose --env-file .env.local \
    -f docker-compose.yaml -f docker-compose.override.yaml \
    -f docker-compose.pdf.yaml up -d --no-build --force-recreate morphic
)
```

This optional override consolidates the R2 and login settings. Include it with the two base Compose files whenever you recreate this setup. Keep .env.local private.

### Create a local account and test the PDF

1. Open [Morphic sign-up](http://localhost:3003/auth/sign-up) and create a local email-and-password account. The first account becomes the instance admin. Use localhost for this walkthrough. Existing anonymous chats may not show up under your account. [Better Auth setup](https://github.com/miurla/morphic/blob/main/docs/CONFIGURATION.md#better-auth)
2. In a new Quick chat, **select Gemini 3.1 Flash-Lite in the model picker**. Adding the key does not switch models automatically.
3. Attach a public or dummy PDF under 5 MB and send it with “What’s the title of the PDF? Quote one sentence from page one.” Compare the quote with the actual page.
4. Open Library and verify the PDF is listed. A file appearing in Library verifies upload and storage. A matching quote verifies PDF reading.
5. For the local web-search demo, select the Ollama model in a new chat. In Morphic’s Ollama adapter, vision models accept images and the adapter rejects raw PDF attachments. [Ollama adapter source](https://github.com/jagreehal/ai-sdk-ollama/blob/main/packages/ai-sdk-ollama/src/utils/convert-to-ollama-messages.ts)

The current Morphic upstream code allows up to [three attachments per message](https://github.com/miurla/morphic/blob/main/lib/utils/attachment-limits.ts) and [5 MB per file](https://github.com/miurla/morphic/blob/main/app/api/upload/route.ts). R2 Standard includes 10 GB-months, one million Class A operations and ten million Class B operations monthly. Overage can incur charges. Gemini 3.1 Flash-Lite has free input and output usage within project quotas. Check your Google AI Studio project limits. [R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)

## Other optional checks

- **Adaptive research.** Select Adaptive in a fresh chat to try deeper research. Open a citation and check Tavily usage after the run. Quick was verified for the tutorial. Adaptive can make more search calls.
- **Chat history and follow-ups.** Refresh, reopen a chat while signed in, and ask a follow-up. Use the same PDF-capable model if the follow-up needs the PDF. Keep the database volume when stopping the project. Running **docker compose down -v** deletes saved data.
- **Image and video search.** Brave is optional and was not configured for this walkthrough. Chat sharing is also outside this setup.

## Common errors

| Symptom | Fix |
| --- | --- |
| Ollama opens a picker | Press Control+C. Run `ollama list`. Select the model in Morphic. |
| AI service is not configured correctly | Check the Ollama URL, keep Ollama running, and comment out the OpenAI placeholder if you copied the upstream template. |
| Tavily key missing | The line starts with `TAVILY_API_KEY=`, with the key immediately after `=` and no leading `#`. Replace any placeholder and remove duplicate active settings. Save and rerun startup. |
| `command not found` | Exit Nano before pasting shell commands. Paste the key into the settings file after the equals sign. If it was exposed, revoke it and replace it. |
| Compose rejects `!override` or `!reset` | Update Docker Desktop and check `docker compose version`. |
| Port 3003 is taken | Change the middle number in `127.0.0.1:3003:3000`, rerun startup, and open the new port. |
| Upload fails with a TLS handshake error | Check R2_ACCOUNT_ID. The 32-character Account ID alone fixed this on the test Mac. Match a jurisdictional bucket to Cloudflare’s endpoint if applicable. |
| R2 rejects a signature | Check that the two S3 keys came from the same R2 token and were copied into the corresponding fields. Scope Object Read & Write to the correct bucket. |
| Library is unavailable in anonymous mode | Enable Better Auth and sign in locally. Anonymous chats can be separate from account history. |
| PDF uploads but Morphic cannot generate an answer | Open a new chat, explicitly choose Gemini and send a typed question with the PDF. The Ollama adapter accepts images as file attachments. |
| Gemini key is loaded but PDF still errors | Verify the selected model. Try a short text-only Gemini prompt first. If it works, retry with a small PDF and check the latest Morphic log without sharing signed URLs. |
| Key paste returns command not found | Run the credential prompt command first. Paste the value only when that prompt is visible. Replace exposed credentials. |

To check whether the running container got a key without printing it, run from `~/morphic`:

```bash
(
  unset TAVILY_API_KEY
  GITHUB_REPOSITORY=miurla/morphic docker compose --env-file .env.local \
    -f docker-compose.yaml -f docker-compose.override.yaml \
    exec -T morphic node -e 'console.log(process.env.TAVILY_API_KEY?.startsWith("tvly-") ? "Key loaded" : "Key missing")'
)
```

## What is free?

Morphic is open source, and Ollama runs the model locally. Tavily receives the web queries and offers 1,000 free API credits per month. Basic search calls use one credit and advanced calls use two. One question can trigger several calls. [Tavily credits](https://docs.tavily.com/documentation/api-credits) · [Student offer](https://help.tavily.com/articles/6606514713-student-account) · [Upstream Docker guide](https://github.com/miurla/morphic/blob/main/docs/DOCKER.md)
