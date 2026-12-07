# Build your own Perplexity-style search on a Mac

Morphic provides the search interface, Ollama runs Qwen locally, and Tavily retrieves live web results. This is a companion setup guide for the upstream [Morphic project](https://github.com/miurla/morphic). The local stack worked on my Mac after correcting the Tavily setting. The commands below consolidate the fixes from that run. The exact version and image digest from that run are unrecorded.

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

## Common errors

| Symptom | Fix |
| --- | --- |
| Ollama opens a picker | Press Control+C. Run `ollama list`. Select the model in Morphic. |
| AI service is not configured correctly | Check the Ollama URL, keep Ollama running, and comment out the OpenAI placeholder if you copied the upstream template. |
| Tavily key missing | The line starts with `TAVILY_API_KEY=`, with the key immediately after `=` and no leading `#`. Replace any placeholder and remove duplicate active settings. Save and rerun startup. |
| `command not found` | Exit Nano before pasting shell commands. Paste the key into the settings file after the equals sign. If it was exposed, revoke it and replace it. |
| Compose rejects `!override` or `!reset` | Update Docker Desktop and check `docker compose version`. |
| Port 3003 is taken | Change the middle number in `127.0.0.1:3003:3000`, rerun startup, and open the new port. |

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
