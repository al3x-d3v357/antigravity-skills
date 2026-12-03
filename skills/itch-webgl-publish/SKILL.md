---
name: itch-webgl-publish
description: >-
  Padroniza o pipeline completo de build Web/WebGL (Unity 6+ via unity CLI e Godot 4 via CLI headless), empacotamento .zip, preparação de capas 630x500 e publicação de protótipos jogáveis no navegador no itch.io (conta asassia).
---

# itch.io WebGL Publish Workflow (`asassia`)

Use esta skill sempre que o Alex pedir para buildar protótipos **Unity** ou **Godot** para navegador (Web / WebGL) e publicar/atualizar no **itch.io**.

---

## 1. Build WebGL — Unity 6+ (`unity` CLI)

1. Criar o perfil `WebGL` no projeto (caso ainda não exista):
   ```powershell
   unity build "D:\Projetos\Unity\<projeto>" --create-profile WebGL --non-interactive
   ```
2. Compilar o projeto usando `--profile WebGL`:
   ```powershell
   unity build "D:\Projetos\Unity\<projeto>" --profile WebGL --output "D:\Projetos\Unity\<projeto>\Builds\WebGL" --no-tail --non-interactive
   ```
3. **Concorrência:** rodar no máximo **1 a 2 builds Unity simultâneas** para evitar *thread pool starvation* e disputa de CPU/RAM durante a compilação IL2CPP/Emscripten (`C_WebGL_wasm` / `Link_WebGL_wasm`).

---

## 2. Build Web — Godot 4.x (Headless CLI)

1. Verificar se os templates Web estão instalados em:
   `%APPDATA%\Godot\export_templates\<versao>.stable\` (ex.: `4.7.2.stable`, contendo `web_nothreads_release.zip`, `web_release.zip`, `version.txt`, etc.).
2. Garantir `export_presets.cfg` com `platform="Web"` e `variant/thread_support=false` (para rodar direto no iframe do itch.io sem depender de `SharedArrayBuffer`).
3. Exportar em modo headless:
   ```powershell
   & "D:\Programas\Godot_v4.7.2\Godot_v4.7.2-stable_win64_console.exe" --headless --path "D:\Projetos\Godot\<projeto>" --export-release "Web" "Builds/Web/index.html"
   ```

---

## 3. Empacotamento `.zip`

- Compactar o **conteúdo interno** da pasta `WebGL` ou `Web` (garantindo `index.html` na raiz do `.zip`):
  ```powershell
  Compress-Archive -Path "D:\Projetos\<Engine>\<projeto>\Builds\WebGL\*" -DestinationPath "D:\Projetos\<Engine>\<projeto>\Builds\<projeto>_WebGL.zip" -Force
  ```
- Manter cada `.zip` abaixo de **50 MiB** quando for enviar via automação de navegador.

---

## 4. Imagem de Capa (`630x500`)

- **Padrão obrigatório:** `630x500` pixels (PNG).
- **O que usar:** prints reais de gameplay limpos (sem janelas do OBS/editor) ou arte de capa dedicada ao estilo do jogo (sem texto, sem rosto de devlog e sem marca d'água).
- **Nunca usar:** thumbnails de vídeo do YouTube com texto/rosto ou renders isolados sem contexto do jogo.

---

## 5. Publicação no itch.io (`https://itch.io/game/new`)

1. **Conta:** `asassia` (`https://itch.io/dashboard`).
2. **Configurações do projeto:**
   - **Classification:** `Games`
   - **Kind of project:** `HTML`
   - **Upload:** enviar o `<projeto>_WebGL.zip` e marcar **"This file will be played in the browser"**
   - **Cover Image:** enviar a capa `630x500` PNG
   - **Short description:** objetiva, em português, **SEM emojis**
   - **Visibility:** salvar em **Draft** por padrão (para validação no navegador) ou **Public** quando solicitado.
3. Registrar o envio em `C:\Users\alexa\.social_sessions\itch_posts_history.json`.
