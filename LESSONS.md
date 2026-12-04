# LESSONS (skill tauri-build)
Formato: data | problema | causa | correzione | stato. Max 60 righe, unire i doppioni.

2026-12-03 | copia artefatti fallita su Windows | jq emette CRLF | `tr -d '\r'` nel workflow | CHIUSA
2026-12-03 | job macOS annullato 2 volte dopo 15 min | runner arm64 GitHub pieni | default macos_runner=macos-15-intel (dmg comunque universal) | APERTA (riprovare macos-latest ogni tanto)
2026-12-03 | creazione repo e impostazioni Actions via API rifiutate | proxy della sessione | usare Claude in Chrome (Jacopo loggato) | CHIUSA
2026-12-04 | download artefatti dal container fallito | proxy blocca blob.core.windows.net | consegnare il link della run | APERTA (valutare download dal Mac)
