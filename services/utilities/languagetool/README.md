# LanguageTool (Self-Hosted Grammar & Style API)

LanguageTool (`erikvl87/languagetool:latest`) is a self-hosted, privacy-first grammar, spelling, and style checker REST API. Mounted with the official English N-gram dataset, it catches context-dependent word confusion errors (such as *their/there* or *breaks/brakes*) and ranks suggestions using statistical phrase probabilities without sending any text to third-party servers.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `erikvl87/languagetool:latest` |
| **Local API Endpoint** | `http://<SERVER_IP>:8010/v2` |
| **Public Endpoint (Cloudflare Tunnel)** | `https://languagetool.<YOUR_DOMAIN>/v2` |
| **N-Gram Dataset Path** | `/mnt/main_pool/Docker_Configs/languagetool/ngrams` (mounted `:ro` at `/ngrams`, `langtool_languageModel=/ngrams`) |
| **JVM Memory Limits** | `Java_Xms=512m`, `Java_Xmx=1536m` |
| **TrueNAS Dockge Stack** | `/mnt/main_pool/Docker_Configs/stacks/languagetool/compose.yaml` |

---

## English N-Gram Setup

Download and extract the English N-gram dataset (~8.5 GB compressed) before starting the container so `<LANGUAGETOOL_NGRAMS_DIR>/en/` contains `1grams`, `2grams`, and `3grams`:

```bash
mkdir -p /mnt/main_pool/Docker_Configs/languagetool/ngrams
curl -fLS -o /mnt/main_pool/Docker_Configs/languagetool/ngrams/ngrams-en.zip \
  https://languagetool.org/download/ngram-data/ngrams-en-20150817.zip
unzip -q /mnt/main_pool/Docker_Configs/languagetool/ngrams/ngrams-en.zip \
  -d /mnt/main_pool/Docker_Configs/languagetool/ngrams
rm -f /mnt/main_pool/Docker_Configs/languagetool/ngrams/ngrams-en.zip
```

---

## Deployment

1. **Configure Environment**:
   ```bash
   cp .env.example .env
   ```

2. **Start the Stack**:
   ```bash
   docker compose up -d
   ```

3. **TrueNAS Dockge**:
   - On TrueNAS, this service is deployed via Dockge at `/mnt/main_pool/Docker_Configs/stacks/languagetool/compose.yaml` and exposed remotely through the `TrueNAS` Cloudflare Tunnel (`languagetool.<YOUR_DOMAIN>` -> `http://<SERVER_IP>:8010`).

---

## Browser Extension & Verification

> [!NOTE]
> LanguageTool runs as a headless REST API server rather than a web dashboard. Opening `http://<SERVER_IP>:8010/` directly in a browser returns `Error: Missing arguments for LanguageTool API`, which confirms the server is healthy.

1. **Official Browser Extension**:
   - Open the LanguageTool browser extension → **Settings** → **Advanced settings** (or **Experimental settings**).
   - Select **Other server** and enter:
     ```text
     https://languagetool.<YOUR_DOMAIN>/v2
     ```

2. **Verify Context & N-Gram Detection (`curl`)**:
   ```bash
   curl -s -X POST https://languagetool.<YOUR_DOMAIN>/v2/check \
     --data-urlencode 'text=I went to there house and hit the breaks.' \
     --data 'language=en-US'
   ```
