---
name: blender-tiktok-timelapse
description: >-
  Padroniza a criação e renderização de timelapses verticais 9:16 (1080x1920, 24 FPS)
  no Blender para TikTok, Shorts e Reels: montagem granular peça por peça com pop-in
  centralizado, zoom dinâmico da câmera em cada encaixe, inspeção 360°, ações de
  locomoção/combate, correção de reflexo Flat Graphic Pop, pipeline rápido via FFmpeg
  (720x1280 -> 1080x1920 Lanczos) e marca d'água "asass".
---

# Blender TikTok Timelapse (9:16 Vertical + Zoom Dinâmico)

Padroniza a produção de vídeos **timelapse verticais (1080×1920, 24 FPS)** de personagens e modelos 3D no **Blender (EEVEE)** com acabamento profissional para TikTok, YouTube Shorts e Reels.

---

## 1. Regras de Ouro de Iluminação e Shader (Flat Graphic Pop)

1. **Evitar estouro especular no `Glossy BSDF`**:
   - Quando o `Studio_World` usa fundo claro (ex.: `#F4F3EE`, `Strength = 1.0`), o nó `ShaderNodeBsdfGlossy` reflete o céu inteiro e lava as cores base.
   - Use **`ShaderNodeLightPath -> Is Camera Ray`** no `World` para que o fundo claro apareça apenas para a câmera, mantendo o ambiente escuro (`Strength = 0.0`) para reflexos:
     - `Light Path (Is Camera Ray)` -> `Mix Shader (Fac)`
     - Entrada 1: `Background (0, 0, 0, Strength=0.0)`
     - Entrada 2: `Background (cor do fundo, Strength=1.0)`

---

## 2. Montagem Granular com Pop-in Centralizado e Zoom Dinâmico

1. **Pop-in centralizado sem deslocar do chão (`Z=0`)**:
   - Objetos gerados em `bmesh` costumam ter origem em `(0, 0, 0)`. Escalar apenas `obj.scale` faz a peça voar a partir do chão.
   - Calcule o centro dos vértices da malha e aplique:
     ```python
     obj.scale = (sc, sc, sc)
     obj.location = center * (1.0 - sc)
     ```
   - Isso mantém cada peça travada no próprio centro durante o overshoot (`0.0001 -> 1.14 -> 1.0`), preservando 100% a compatibilidade com o modificador `Armature`.

2. **Zoom dinâmico da câmera (`Studio_Camera` + `Studio_CamTarget`)**:
   - Anime `cam.location`, `cam.data.lens` e `target.location` para acompanhar cada região conforme ela se encaixa:
     - **Corpo / Colarinho** (`lens ~72`, distância moderada)
     - **Cabeça / Orelhas** (`lens ~74–76`)
     - **Visor / Olhos LED** (`lens ~80`, `y ~ -2.85`, mantendo margem para não cortar laterais)
     - **Núcleo / Reator Peitoral** (`lens ~80`, `y ~ -2.85`)
     - **Mochila Dorsal / Propulsor** (girando `Root` para ~`155°–170°` no encaixe traseiro)
     - **Braços e Juntas** (`lens ~70`)
     - **Pull-back final** (`lens ~65`, `y ~ -4.35`) revelando o personagem completo.

---

## 3. Pipeline Rápido de 1 Minuto (60s = 1440 frames @ 24 FPS)

Para evitar renderizações longas em 1080×1920 puro:
1. **Renderização Modular em Blender**:
   - Renderize cada bloco único em **`720×1280` (`JPEG`, `quality=95`, `taa_render_samples=6`)** (~0,3s/frame no EEVEE).
   - Blocos recomendados:
     - `01_assembly` (~168 frames / 7s): montagem granular com zoom dinâmico.
     - `02_turntable` (~96 frames / 4s): inspeção 360° com leve zoom.
     - Ações do rig (`Idle`, `Walk`, `Run`, `Shoot`, `SpinSlash`, `LaserBeam`, `Combo`, `HeroPose`).
2. **Montagem Exata de 60s + Upscale + Marca d'Água via FFmpeg**:
   - Gere um `concat.txt` repetindo os ciclos até completar **1440 frames** (`duration 0.0416667` por frame).
   - Codifique com upscale **Lanczos para `1080×1920`** e aplique a marca d'água **`asass`** (conforme `asas-watermark`):
     ```powershell
     ffmpeg -y -f concat -safe 0 -i concat.txt `
       -vf "fps=24,scale=1080:1920:flags=lanczos,drawtext=text='asass':fontfile='C\:/Windows/Fonts/segoeuib.ttf':fontsize=36:fontcolor=0x1C1728@0.5:x=w-tw-48:y=48" `
       -c:v libx264 -crf 18 -pix_fmt yuv420p -movflags +faststart output_1min_asas.mp4
     ```

---

## 4. Validação Visual Obrigatória

- Antes de entregar o MP4 final, inspecione visualmente frames de close-up (ex.: visor e peito) e um frame final com a marca d'água `asass` para confirmar:
  - Nenhum recorte nas bordas durante o zoom máximo;
  - Peças escalando a partir do próprio centro;
  - Cores fiéis à paleta e `asass` legível no canto superior direito.
