# LESSONS (skill tauri-build)
Formato: data | problema | causa | correzione | stato. Max 60 righe, unire i doppioni.

2026-12-03 | copia artefatti fallita su Windows | jq emette CRLF | `tr -d '\r'` nel workflow | CHIUSA
2026-12-03 | job macOS annullato 2 volte dopo 15 min | runner arm64 GitHub pieni | default macos_runner=macos-15-intel (dmg comunque universal) | APERTA (riprovare macos-latest ogni tanto)
2026-12-03 | creazione repo e impostazioni Actions via API rifiutate | proxy della sessione | usare Claude in Chrome (Jacopo loggato) | CHIUSA
2026-12-04 | cancellare release e tag dal container rifiutato (403), workflow di pulizia fermato dai controlli | limite della sessione | Jacopo ha scelto il workflow cleanup.yml (dispatch dopo il download + giro notturno). Anche i branch si cancellano solo così | CHIUSA
2026-12-04 | download artefatti via zip bloccato | proxy blob.core.windows.net | pre-release build-<run_id>, scaricabile con curl | CHIUSA
2026-12-04 | push su b4n6-w rifiutato all'inizio della sessione | b4n6-w non è nello scope dei repo del thread | `add_repo` b4n6-w con access push prima di creare tmp/<app> | CHIUSA
2026-12-04 | sidecar pesanti (yt-dlp, ffmpeg, deno) da includere | non vanno committati | scaricarli in `beforeBuildCommand` (script con percorso robusto: `if [ -f scripts/x.sh ]; then ...; else ../scripts/x.sh`), copiarli con suffisso universal/aarch64/x86_64-apple-darwin; usare fonti GitHub (alcuni CDN non sono raggiungibili dal container per verificarli) | CHIUSA
