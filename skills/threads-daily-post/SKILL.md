---
name: threads-daily-post
description: >-
  Diretrizes e fluxo padrão do Alex (@arthursantos.real / @al3x_d3v357) para postagens diárias no Threads: máximo de 1 post por dia, zero emojis, tom casual de dev/artista 3D, 3 a 5 hashtags contextuais e interação com criadores do nicho.
---

# Threads Daily Post — Regras e Fluxo de Publicação (@arthursantos.real)

Use esta skill sempre que o Alex pedir para postar no Threads ou gerenciar o perfil `@arthursantos.real`.

## 1. Frequência Obrigatória: 1 Post por Dia
- **Limite:** **no máximo 1 publicação por dia** no Threads para manter constância sem saturar o feed.
- Antes de publicar, verificar o histórico em `C:\Users\alexa\.social_sessions\threads_posts_history.json` (ou rodar `python threads_poster.py --history` dentro de `D:\Projetos\automacao-unificada\social-auto-post\scripts\`).
- Se já houver uma publicação com `"success": true` na data de hoje, **não publicar novamente** sem confirmação explícita do Alex — apenas sugerir agendar/guardar o conteúdo para o dia seguinte.

## 2. Estilo, Tom e Formatação
- **ZERO emojis:** nunca usar emojis no texto, hashtags ou respostas.
- **Tom casual e direto de dev/artista 3D:** falar como quem está mostrando progresso real de código, jogo ou modelagem (evitar tom corporativo ou clichê).
- **Pergunta de engajamento:** sempre que fizer sentido, fechar o post com 1 pergunta curta e técnica (ex.: *"O que acham do ajuste da câmera?"* ou *"Como vocês costumam otimizar a malha?"*) para estimular respostas.
- **Hashtags limpas (3 a 5 no máximo):** evitar blocos enormes com 15+ hashtags repetidas. Usar apenas tags diretamente ligadas ao post:
  - Jogos / Unity / Godot: `#gamedev #indiedev #unity3d #godotengine #madewithunity`
  - 3D / Blender / Voxel: `#b3d #blender3d #voxelart #magicavoxel #3dart`

## 3. Comando Padrão de Publicação
Executar a partir de `D:\Projetos\automacao-unificada\social-auto-post\scripts\`:

```powershell
python threads_poster.py --post "Texto casual sem emojis" --hashtags "#gamedev #unity3d #indiedev" --media "D:\caminho\print_ou_render.png"
```

- **Sessão salva em:** `C:\Users\alexa\.social_sessions\session_threads.json`
- **Domínio:** `https://www.threads.com` (não `threads.net`)
- **Perfil Threads (trabalho):** `@arthursantos.real` (`Alex Sandro | asassLab`) — usado atualmente para devlogs e 3D enquanto `@alex_d3v33` não existe no Threads.
- **Perfil Instagram (trabalho):** `@alex_d3v33` (`Alex Sandro Arthur`).

## 4. Música em Alta no Threads Web
- No compositor do `threads.com` (`Novo post`), o botão **Adicionar música** abre a busca e a aba **Em alta**.
- **Limitação:** no Threads Web, a música é anexada como um **card de música/letra** separado junto com a mídia (não é mixada dentro da faixa de áudio do vídeo como no Instagram Reels).
- **Filtro obrigatório:** **evitar músicas brasileiras** (para não incluir palavrões/conteúdo explícito); priorizar faixas internacionais limpas ou instrumentais.

## 5. Otimização e Análise de Perfil (Threads & Instagram)
- **Bio e Links (`@alex_d3v33` no Instagram e `@arthursantos.real` no Threads):**
  - Manter link externo ativo no Instagram (ex.: `github.com/al3x-d3v357`, itch.io ou portfólio).
  - Evitar siglas soltas na bio (ex.: trocar "CDC" por "Ciência da Computação") e destacar ferramentas principais (`Unity 6`, `Godot`, `Blender`, `DragonBones`, `2D/3D`).
  - Alinhar a identidade entre Instagram de trabalho (`@alex_d3v33`) e Threads (`@arthursantos.real` ou criar `@alex_d3v33` no Threads).
- **Cadência sem Rajadas:**
  - Nunca postar vários itens em sequência no mesmo dia/minuto (evitar rajadas como os 6 renders sem legenda no Instagram ou múltiplos posts seguidos no Threads). Manter 1 post/dia no Threads e 3 a 4 posts/semana no Instagram.
- **Legenda Obrigatória:** nunca publicar imagem ou vídeo sem texto; sempre descrever brevemente o que está sendo mostrado, fechar com 1 pergunta curta e usar de 3 a 5 hashtags limpas (evitar blocos com 14+ hashtags).
- **Qualidade Visual e Capas:** evitar gravações cruas de desktop mostrando janelas do OBS ou telas de login; recortar para o viewport do jogo/editor e definir capas nítidas nos Reels.
- **Fixados e Destaques:** fixar até 3 posts principais (melhores showcases) e organizar Destaques temáticos no Instagram (`Royulow`, `3D / Voxel`, `2D Rigging`, `Unity / Godot`).

## 6. Rotina de Crescimento no Nicho
- Manter os **Interesses** do perfil alinhados (`Blender`, `Game Dev`, `3D Art`, `Unity`, `Indie Games`).
- Seguir e interagir (curtidas e comentários curtos sem emojis) com criadores ativos de `blender3d`, `voxelart`, `unity3d`, `godot` e `indiedev`.
