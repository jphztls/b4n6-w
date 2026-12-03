# Build Tauri (servizio di compilazione)

Repo di sola build: compila app Tauri v2 con GitHub Actions e restituisce gli artefatti.

## Uso rapido
Actions → **Build Tauri** → Run workflow. Input:
- `source_repo` (owner/nome del progetto da compilare; vuoto = app di prova `sample-app/`)
- `source_ref` (branch/tag/commit), `project_path` (cartella con `src-tauri/`, vuoto = auto)
- `windows` (exe + msi + NSIS), `macos` (universal Apple Silicon + Intel: .app/.dmg), `linux` (AppImage + deb + rpm, default off)

Gli artefatti si scaricano dalla pagina della run (sezioni `windows`, `macos-universal`, `linux`).
Repo sorgente privato: passare il secret `source_token` (PAT con lettura contenuti) quando si usa `workflow_call`, oppure aggiungerlo come secret.

## Da riga di comando (per una skill)
gh workflow run build.yml -R jphztls/b4n6-w -f source_repo=jphztls/mia-app -f linux=true
gh run watch -R jphztls/b4n6-w ; gh run download <id> -R jphztls/b4n6-w

## Note
- Le build non sono firmate: macOS mostrerà l'avviso Gatekeeper (tasto destro → Apri), Windows SmartScreen.
- Linux si compila solo su Linux (non cross-compilabile da Mac/Win): per questo è un job a parte.
- Repo pubblico = minuti Actions gratuiti; se privato i runner macOS pesano 10x.
