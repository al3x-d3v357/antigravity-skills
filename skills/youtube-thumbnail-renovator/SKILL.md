---
name: youtube-thumbnail-renovator
description: Padroniza o fluxo completo de diagnóstico de engajamento no YouTube Studio e renovação de capinhas (thumbnails) a partir de prints reais dos melhores momentos do vídeo: extração com yt-dlp/ffmpeg em D:\temp_yt_frames\, recorte limpo com Pillow, upload ao Canva via create-upload-url + curl.exe, estilização em arte via generate-image com imageReferences, aplicação no template Canal capinha Arthur (DAHPkFMx6Sg) e envio em segundo plano ao YouTube Studio via Playwright headless.
---

# Renovação de Capinhas com Prints Reais do Vídeo

Use esta skill sempre que o usuário pedir para analisar vídeos com baixo engajamento/CTR no YouTube e renovar as capinhas no Canva usando trechos/prints reais dos melhores momentos de cada vídeo.

## 1. Diretório de Trabalho (Disco D:)
- Salvar todos os vídeos temporários, frames extraídos, recortes e PNGs exportados em `D:\temp_yt_frames\`.
- Nunca salvar arquivos de mídia temporários no disco `C:`.

## 2. Captura e Recorte dos Melhores Momentos
1. Baixar apenas o stream de vídeo (até 720p) com `yt-dlp`:
   ```powershell
   python -m yt_dlp -q --no-warnings -f "bv*[height<=720]/bv*/b" -o "D:\temp_yt_frames\%(id)s.%(ext)s" "https://www.youtube.com/watch?v=<VIDEO_ID>"
   ```
2. Extrair 4 frames candidatos dos momentos de maior ação/resultado usando `ffmpeg`:
   ```powershell
   ffmpeg -y -loglevel error -ss <HH:MM:SS> -i "D:\temp_yt_frames\<VIDEO_ID>.mp4" -frames:v 1 -q:v 2 "D:\temp_yt_frames\<VIDEO_ID>_1.jpg"
   ```
3. Inspecionar os frames com `read_file` para escolher o melhor enquadramento (personagem, arma, interface ou modelo 3D em destaque).
4. Recortar com Pillow (`PIL`) removendo barras de tarefas, legendas, overlays e webcam, salvando em `D:\temp_yt_frames\crop_<N>.png`.

## 3. Transformação do Print em Arte no Canva
1. Chamar `create-upload-url` no MCP `canva_canva` para obter uma URL de uso único.
2. Enviar os bytes brutos via `curl.exe` (evitar `urllib` puro para não tomar 403 do Cloudflare):
   ```powershell
   curl.exe -s -X POST -H "Content-Type: application/octet-stream" --data-binary "@D:\temp_yt_frames\crop_<N>.png" "<UPLOAD_URL>"
   ```
   A resposta retorna `{"mediaId":"..."}`.
3. Chamar `generate-image` com `aspectRatio: "SQUARE_1_1"` e `imageReferences: [{"type": "MEDIA", "id": "<mediaId>"}]`, instruindo a transformar o elemento exato do print em arte estilizada de alto contraste (paleta azul/roxo/ciano neon, fundo escuro limpo, sem menus de software, sem grade e sem legendas).
4. Fazer polling com `get-generate-image-job` até `status: "SUCCESS"` e guardar o `mediaId` resultante.

## 4. Aplicação no Template `Canal capinha Arthur` (`DAHPkFMx6Sg`)
Seguir a identidade visual do canal mantendo o layout limpo e legível no celular:
1. Abrir transação via `read-design` (`design_id: "DAHPkFMx6Sg"`, `open_transaction: true`).
2. **Limpeza visual (se ainda houver elementos antigos na página):** remover o diagrama de círculos à direita, os 4 ícones pequenos do rodapé, seus 3 divisores e 4 rótulos minúsculos, além da foto antiga quando o destaque principal for a arte do vídeo.
3. **Imagem de destaque à direita:** posicionar a arte gerada cobrindo a metade direita (`left: 560, top: 0, width: 720, height: 720`).
4. **Textos curtos e sem quebra de linha:**
   - Top badge: máx. ~18 chars (ex: `GODOT + MCP • 2D`)
   - Linha 1 (branca): máx. ~6–7 chars (ex: `2D + IA`, `RIFLE`, `GHOST`, `GAMEPAD`)
   - Linha 2 (azul itálico): máx. ~5–6 chars (ex: `LISO!`, `FPS 3D`, `3D ISO`, `TURBO!`)
   - Pílula esquerda (ciano): máx. ~8–9 chars
   - Pílula direita (roxa): máx. ~9–10 chars
5. **Inspecionar sempre o preview (`media_0.png`)** com `read_file` após `edit-design` (`finalize: "keep_open"`). Se alguma letra encostar na imagem ou quebrar linha, ajustar `font_size` / `width` via `format_text` / `resize_element` antes de dar `finalize: "commit"`.
6. Exportar via `export-design` (`type: "png", width: 1280, height: 720`) e baixar para `D:\temp_yt_frames\thumb_<N>.png`.

## 5. Aplicação em Segundo Plano no YouTube Studio (OBRIGATÓRIO)
- **NÃO usar o subagente `browser` na tela** para enviar capinhas no YouTube Studio.
- Executar via Python + Playwright (`headless=True`) usando o perfil persistente `~/.youtube_studio_profile`:
  - Acessar `https://studio.youtube.com/video/<VIDEO_ID>/edit`.
  - Enviar `D:\temp_yt_frames\thumb_<N>.png` via `input[id='file-loader']` (`set_input_files`).
  - Se houver erro de digitação ou título genérico ("Showcase", "Speed Modeling"), corrigir o título antes de salvar.
  - Clicar em `#save` (`ytcp-button#save`) quando habilitado e salvar screenshot de confirmação em `D:\temp_yt_frames\yt_saved_<VIDEO_ID>.png`.
