# Build your own Perplexity for free (Mac and Windows setup guide)

This is the companion guide to my video on building your own Perplexity-style AI search engine for free. It uses the open-source [Morphic](https://github.com/miurla/morphic) project:

- **Docker** runs the app and everything behind it.
- **Ollama** runs the AI model (Qwen 3 8B) on your own computer and writes the search answers.
- **Tavily** finds live web pages for the answers to cite.
- **Gemini** reads the PDFs you upload, **Cloudflare R2** stores them, and a **local account** saves your chats and files in Library.

It works on a Mac or on a 64-bit Windows 10 (22H2) or Windows 11 PC. Steps 1–3, 5 and 6 are the same on both. Step 4 has a [Mac version](#step-4-on-a-mac) and a [Windows version](#step-4-on-windows), so follow the one for your computer.

The steps follow the same order as the video. You can also send this whole page to your AI assistant and ask it to set things up for you.

Every error I hit while setting this up, plus common ones other Morphic users have reported, is in [Common errors](#common-errors) at the bottom.

**Keep every key out of screenshots, recordings and Git.** If a key ever shows up on screen, revoke it and make a new one.

## Step 1: Install Docker

Install and open [Docker Desktop](https://www.docker.com/products/docker-desktop/). It's free for personal use. Wait until it says the engine is running. You need Docker Compose 2.24.4 or newer. Check with this in Terminal (Mac) or PowerShell (Windows):

```bash
docker compose version
```

**On Windows:** keep **Use WSL 2** ticked when the installer asks, and restart if it tells you to. To open PowerShell, press the Windows key, type **PowerShell** and open **Windows PowerShell** (no need to run it as administrator). Use the same PowerShell window for the rest of this guide.

## Step 2: Choose a model

Install and open Ollama for [Mac](https://ollama.com/download/mac) or [Windows](https://ollama.com/download/windows). On Windows it runs from the system tray near the clock. Then check which models you already have:

```bash
ollama list
```

If `qwen3:8b` is missing, run `ollama pull qwen3:8b`. It's about a 5 GB download. On Windows, Ollama uses a supported NVIDIA or AMD graphics card if you have one, and runs on the processor otherwise, which works but answers more slowly.

## Step 3: Get your keys

You need three free accounts. Keep each page open until you've copied what you need.

1. **Tavily (web search):** sign up at the [Tavily dashboard](https://app.tavily.com/) and copy your API key. The free plan gives you 1,000 credits a month, and no credit card is needed.
2. **Gemini (reads your PDFs):** create an API key in [Google AI Studio](https://aistudio.google.com/apikey).
3. **Cloudflare R2 (stores your files):**
   - In [Cloudflare](https://dash.cloudflare.com/), open **Storage & databases → R2 → Overview**. Create a private **Standard** bucket named **morphic-uploads**.
   - On the **R2 Overview** page, choose **Account Details → API Tokens → Manage** and create an R2 token. Choose **Object Read & Write**, limited to that one bucket. Copy the **Access Key ID** and the **Secret Access Key** from the same token. [Cloudflare R2 credentials guide](https://developers.cloudflare.com/r2/get-started/s3/)
   - Copy the **Cloudflare Account ID** from R2 Overview. Use only the 32-character ID, with nothing else. If Cloudflare shows a jurisdiction-specific endpoint, such as the EU or US endpoint, use that exact endpoint URL as `S3_ENDPOINT` in your settings file. [Endpoint details](https://developers.cloudflare.com/r2/api/tokens/)

Ollama can't read PDFs in this setup, so files go to Gemini. Google processes any file you send it, so use files you're happy to share.

## Step 4 on a Mac

On Windows, skip to [Step 4 on Windows](#step-4-on-windows).

### 4a. Download Morphic and add your search settings

```bash
cd ~
git clone https://github.com/miurla/morphic.git
cd morphic
nano .env.local
```

If you already cloned Morphic, use `cd ~/morphic` and open your existing `.env.local`. Put these settings on separate lines, and put your actual Tavily key right after the equals sign.

```dotenv
OLLAMA_BASE_URL=http://host.docker.internal:11434
TAVILY_API_KEY=tvly-replace-with-your-key
```

Save with Control+O, Return, then Control+X. If you copied the upstream example file, comment out its OpenAI placeholder line and replace its existing Tavily line instead of adding a second one.

### 4b. Start Morphic

Paste this at the regular Terminal prompt, after you've left Nano. It creates or replaces a local override file. The app runs on your Mac at port 3003, and the services behind it talk to each other inside Docker.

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

### 4c. Add your Gemini and Cloudflare keys without showing them

In Terminal, run **bash** once so the prompt commands below work on macOS. Run each command on its own. Paste the right value only when its prompt appears, then press Return. The value stays invisible. Keep the same Terminal window open.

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

Then paste this whole block. It saves the keys, turns on local accounts, and restarts Morphic. It keeps any existing account secret, and the config files only contain references to your keys, never the keys themselves.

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

From now on, include all three Compose files whenever you restart this setup: `docker-compose.yaml`, `docker-compose.override.yaml` and `docker-compose.pdf.yaml`. Keep `.env.local` private.

## Step 4 on Windows

Do all of this in **Windows PowerShell**. When you paste a block with several lines, Windows Terminal may warn you that the text has multiple lines. Choose **Paste anyway**, and press Enter if nothing happens after the paste.

### 4a. Download Morphic and add your search settings

If you don't have Git yet, install it, then close PowerShell and open a new window so it can find Git:

```powershell
winget install --id Git.Git -e --source winget
```

Then download Morphic and create your settings file:

```powershell
cd ~
git clone --config core.autocrlf=false https://github.com/miurla/morphic.git
cd morphic
notepad .env.local
```

Notepad asks whether to create a new file. Choose **Yes**. If you already cloned Morphic, use `cd ~\morphic` and open your existing `.env.local` the same way. Put these settings on separate lines, and put your actual Tavily key right after the equals sign.

```dotenv
OLLAMA_BASE_URL=http://host.docker.internal:11434
TAVILY_API_KEY=tvly-replace-with-your-key
```

Save with Control+S and close Notepad. If you copied the upstream example file, put a `#` in front of its OpenAI placeholder line and replace its existing Tavily line instead of adding a second one.

### 4b. Start Morphic

Paste this whole block into PowerShell after you've closed Notepad. It creates or replaces a local override file. The app runs on your PC at port 3003, and the services behind it talk to each other inside Docker.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  Set-Location (Join-Path $HOME 'morphic')
  $override = @'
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
'@
  [IO.File]::WriteAllText((Join-Path (Get-Location).Path 'docker-compose.override.yaml'), $override)
  Remove-Item Env:TAVILY_API_KEY -ErrorAction SilentlyContinue
  $env:GITHUB_REPOSITORY = 'miurla/morphic'
  docker compose --env-file .env.local -f docker-compose.yaml -f docker-compose.override.yaml up -d --no-build
  if ($LASTEXITCODE -ne 0) { throw 'Docker Compose could not start Morphic. Check the message above.' }
  docker compose --env-file .env.local -f docker-compose.yaml -f docker-compose.override.yaml ps
}
```

### 4c. Add your Gemini and Cloudflare keys without showing them

Run each command on its own. Paste the right value only when its prompt appears, then press Enter. The value shows as stars. Keep the same PowerShell window open.

```powershell
$r2_access_key = Read-Host 'R2 Access Key ID' -AsSecureString
```

```powershell
$r2_secret_key = Read-Host 'R2 Secret Access Key' -AsSecureString
```

```powershell
$r2_account_id = Read-Host 'Cloudflare Account ID' -AsSecureString
```

```powershell
$gemini_key = Read-Host 'Gemini API key' -AsSecureString
```

Then paste this whole block. It saves the keys, turns on local accounts, and restarts Morphic. It keeps any existing account secret, and the config files only contain references to your keys, never the keys themselves.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  Set-Location (Join-Path $HOME 'morphic')
  $dir = (Get-Location).Path
  function Reveal($secure) { if ($secure) { [Net.NetworkCredential]::new('', $secure).Password } else { '' } }
  $accessKey = Reveal $r2_access_key
  $secretKey = Reveal $r2_secret_key
  $accountId = Reveal $r2_account_id
  $geminiKey = Reveal $gemini_key
  if ($accountId -notmatch '^[0-9a-fA-F]{32}$' -or
      $accessKey -notmatch '^[a-zA-Z0-9]+$' -or
      $secretKey -notmatch '^[a-zA-Z0-9]+$' -or
      $geminiKey -notmatch '^[a-zA-Z0-9_-]+$') {
    throw 'Check the copied credentials and the 32-character R2 Account ID.'
  }

  $envPath = Join-Path $dir '.env.local'
  $lines = @(Get-Content -LiteralPath $envPath | Where-Object {
    $_ -notmatch '^(R2_ACCESS_KEY_ID|R2_SECRET_ACCESS_KEY|R2_ACCOUNT_ID|R2_BUCKET_NAME|GOOGLE_GENERATIVE_AI_API_KEY)='
  })
  $lines += @('',
    "R2_ACCESS_KEY_ID=$accessKey",
    "R2_SECRET_ACCESS_KEY=$secretKey",
    "R2_ACCOUNT_ID=$accountId",
    'R2_BUCKET_NAME=morphic-uploads',
    "GOOGLE_GENERATIVE_AI_API_KEY=$geminiKey")
  if (-not ($lines | Where-Object { $_ -match '^BETTER_AUTH_SECRET=.+' })) {
    $bytes = New-Object byte[] 32
    [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
    $lines += @('', 'BETTER_AUTH_SECRET=' + (-join ($bytes | ForEach-Object { $_.ToString('x2') })))
  }
  $utf8 = New-Object Text.UTF8Encoding $false
  $tmp = "$envPath.tmp"
  try {
    [IO.File]::WriteAllText($tmp, (($lines -join "`n") + "`n"), $utf8)
    Move-Item -LiteralPath $tmp -Destination $envPath -Force
  } finally {
    Remove-Item -LiteralPath $tmp -ErrorAction SilentlyContinue
  }

  $pdf = @'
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
'@
  [IO.File]::WriteAllText((Join-Path $dir 'docker-compose.pdf.yaml'), $pdf, $utf8)

  'TAVILY_API_KEY', 'R2_ACCESS_KEY_ID', 'R2_SECRET_ACCESS_KEY', 'R2_ACCOUNT_ID', 'R2_BUCKET_NAME', 'GOOGLE_GENERATIVE_AI_API_KEY' |
    ForEach-Object { Remove-Item "Env:$_" -ErrorAction SilentlyContinue }
  $env:GITHUB_REPOSITORY = 'miurla/morphic'
  $env:SEARCH_API = 'tavily'
  docker compose --env-file .env.local -f docker-compose.yaml -f docker-compose.override.yaml -f docker-compose.pdf.yaml up -d --no-build --force-recreate morphic
  if ($LASTEXITCODE -ne 0) { throw 'Docker Compose could not restart Morphic. Check the message above.' }
}
```

From now on, include all three Compose files whenever you restart this setup: `docker-compose.yaml`, `docker-compose.override.yaml` and `docker-compose.pdf.yaml`. Keep `.env.local` private.

## Step 5: Create your account

Open [localhost:3003/auth/sign-up](http://localhost:3003/auth/sign-up) and create a local email-and-password account, then sign in. The account lives on your computer, and the first account you create becomes the admin. [Better Auth setup](https://github.com/miurla/morphic/blob/main/docs/CONFIGURATION.md#better-auth)

Do this before your first search. Without an account, Morphic runs in anonymous mode, Library doesn't work, and chats from before you sign up may not show up under your new account.

## Step 6: Test

**Web search.** Open [localhost:3003](http://localhost:3003), start a new chat, select `qwen3:8b` and **Quick**, and ask:

> What's the difference between a flat white and a latte? Cite your sources.

Open one of the sources and check that the page backs up the answer.

**Your files.** Start a new chat and **select Gemini 3.1 Flash-Lite in the model picker**. Adding the Gemini key doesn't switch models on its own. Attach a public or dummy PDF under 5 MB and ask:

> What's the title of the PDF? Quote one sentence from page one.

Compare the quote with the actual page. Then open Library and check the PDF is listed. Seeing it in Library means upload and storage work, and a matching quote means PDF reading works.

For web searches, switch back to the Ollama model in a new chat. Morphic's Ollama adapter accepts images but rejects raw PDFs. [Ollama adapter source](https://github.com/jagreehal/ai-sdk-ollama/blob/main/packages/ai-sdk-ollama/src/utils/convert-to-ollama-messages.ts)

## More to try

- **Deep research.** Select **Adaptive** in a new chat for bigger questions. It runs more searches, so check your Tavily usage afterwards.
- **Follow-ups and saved chats.** Refresh, reopen a chat while signed in, and ask a follow-up. If the follow-up needs the PDF, stay on Gemini.
- **Don't run `docker compose down -v`.** It deletes your saved chats, files list and account.
- **Image and video search** (Brave) and **chat sharing** aren't part of this setup.

## Common errors

### Errors I hit while setting this up

| Symptom | Fix |
| --- | --- |
| Ollama opens a picker in Terminal | Press Control+C. Run `ollama list`. Select the model in Morphic instead. |
| "AI service is not configured correctly" | Check the Ollama URL, keep Ollama running, and comment out the OpenAI placeholder if you copied the upstream example file. |
| Tavily key missing | The line starts with `TAVILY_API_KEY=`, with the key right after `=` and no `#` at the start. Replace any placeholder, remove duplicate lines, save, and restart. |
| `command not found` | Leave Nano before pasting shell commands. Keys go in the settings file after the equals sign, never at the regular prompt. If a key was exposed, revoke it and replace it. |
| Key paste returns `command not found` | Run the credential prompt command first. Paste the value only once that prompt is showing. Replace any exposed key. |
| Compose rejects `!override` or `!reset` | Update Docker Desktop and check `docker compose version`. |
| Port 3003 is taken | Change the middle number in `127.0.0.1:3003:3000`, restart, and open the new port. |
| Upload fails with a TLS handshake error | Check `R2_ACCOUNT_ID`. Using the 32-character Account ID on its own fixed this for me. If your bucket has a jurisdiction-specific endpoint, set it as `S3_ENDPOINT`. |
| "Failed to upload" or R2 rejects a signature | Check that both keys came from the same R2 token and went into the right fields, and that the token has Object Read & Write on the right bucket. Try a small PDF first. |
| Library doesn't work | You're in anonymous mode. Run step 4c (Mac or Windows), then sign up and sign in (step 5). Chats from before signing up may stay separate from your account. |
| PDF uploads but there's no answer | You're probably still on the Ollama model. Open a new chat, choose Gemini, and send a typed question with the PDF. |
| Gemini key is loaded but the PDF still fails | Check which model is selected. Try a short text-only question in Gemini first. If that works, try again with a small PDF. |

### Windows-only errors

| Symptom | Fix |
| --- | --- |
| Docker Desktop says WSL 2 is missing or out of date | Open PowerShell as administrator, run `wsl --update`, then restart your PC and open Docker Desktop again. |
| Docker Desktop says virtualization is turned off | Turn on virtualization (Intel VT-x or AMD-V/SVM) in your PC's BIOS or UEFI settings, then restart. |
| `git` or `ollama` "is not recognized" | Close PowerShell and open a new window after installing. For Ollama, check it's running in the system tray. |
| Notepad saved the file as `.env.local.txt` | Run `Rename-Item .env.local.txt .env.local` in `~\morphic`. Check with `Get-ChildItem -Force .env*`. |
| A pasted block only shows `>>` and waits | The paste missed the closing `}`. Press Control+C and paste the whole block again, from `& {` to the last `}`. |
| Morphic can't reach Ollama even though `ollama list` works | Make sure Ollama is running in the tray. If it still fails, open Ollama's settings and turn on **Expose Ollama to the network**, then restart Ollama and run the Windows step 4c again. Turn it off again if you're on a public network. |

### Errors other Morphic users have reported

| Symptom | What to check |
| --- | --- |
| Ollama "ConnectionRefused" at `localhost:11434` ([#703](https://github.com/miurla/morphic/issues/703)) | Inside Docker, `localhost` means the container, not your computer. Use `OLLAMA_BASE_URL=http://host.docker.internal:11434` and keep Ollama open. |
| "Provider ollama is not available (API key not configured or base URL not set)" ([#382](https://github.com/miurla/morphic/issues/382)) | `OLLAMA_BASE_URL` isn't reaching the app. Check the line in `.env.local`, then restart with `--force-recreate morphic`. |
| Only OpenAI models show up, no Ollama models ([#796](https://github.com/miurla/morphic/issues/796)) | Same check as above, then confirm `ollama list` shows your model. |
| Can't create a user in the Docker version ([#570](https://github.com/miurla/morphic/issues/570)) | Accounts are off by default. Step 4c turns them on with Better Auth, then sign up at `/auth/sign-up`. |
| File uploads don't work in Docker ([#798](https://github.com/miurla/morphic/issues/798), [#822](https://github.com/miurla/morphic/issues/822)) | Docker doesn't include file storage. Check all four R2 settings, the 32-character Account ID, and the token's bucket access. |
| "Unable to download content from the provided URL before the timeout" ([#1087](https://github.com/miurla/morphic/issues/1087)) | The model couldn't fetch the file in time. Start a new chat with a smaller file, because a failed attachment is retried on every later message in that chat. |
| `ERR_TLS_CERT_ALTNAME_INVALID` in the logs ([#550](https://github.com/miurla/morphic/issues/550)) | One website in the results has a certificate problem. It's that site, not your setup. |

### Check whether Morphic received your Tavily key

These only print whether the key arrived, never the key itself. On a Mac, run this from `~/morphic`:

```bash
(
  unset TAVILY_API_KEY
  GITHUB_REPOSITORY=miurla/morphic docker compose --env-file .env.local \
    -f docker-compose.yaml -f docker-compose.override.yaml \
    exec -T morphic node -e 'console.log(process.env.TAVILY_API_KEY?.startsWith("tvly-") ? "Key loaded" : "Key missing")'
)
```

On Windows, paste this into PowerShell:

```powershell
& {
  Set-Location (Join-Path $HOME 'morphic')
  Remove-Item Env:TAVILY_API_KEY -ErrorAction SilentlyContinue
  $env:GITHUB_REPOSITORY = 'miurla/morphic'
  docker compose --env-file .env.local -f docker-compose.yaml -f docker-compose.override.yaml exec -T morphic node -e 'console.log(process.env.TAVILY_API_KEY?.startsWith(''tvly-'') ? ''Key loaded'' : ''Key missing'')'
}
```

A "Key loaded" result only means the key arrived. A cited answer in step 6 confirms Tavily accepted it.

## What's free?

- **Morphic** is open source, and **Docker Desktop** is free for personal use.
- **Ollama** runs the model on your own computer.
- **Tavily** gives you 1,000 free credits a month. A basic search uses one credit, an advanced one uses two, and one question can run several searches. Verified students can get more. [Tavily credits](https://docs.tavily.com/documentation/api-credits) · [Student offer](https://help.tavily.com/articles/6606514713-student-account)
- **Cloudflare R2** includes 10 GB of storage, one million Class A operations and ten million Class B operations each month. Going over can cost money. [R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- **Gemini 3.1 Flash-Lite** is free within your Google AI Studio project limits. [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- Morphic currently allows up to [three attachments per message](https://github.com/miurla/morphic/blob/main/lib/utils/attachment-limits.ts) and [5 MB per file](https://github.com/miurla/morphic/blob/main/app/api/upload/route.ts).

Your electricity, internet and storage are still part of running it. For the full Docker options, see the [upstream Docker guide](https://github.com/miurla/morphic/blob/main/docs/DOCKER.md).
