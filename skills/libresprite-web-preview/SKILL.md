---
name: libresprite-web-preview
description: >-
  Padroniza a criação e visualização rápida de personagens e animações em pixel art:
  gera scripts JS (ES5) compatíveis com LibreSprite v1.3 e cria um visualizador web
  interativo (preview.html) com shim da API do LibreSprite, controle de animações e
  camadas, e exportação de Sprite Sheet PNG para abrir/importar diretamente no LibreSprite.
---

# LibreSprite Web Preview & Pixel Art Workflow

Fluxo ágil para criar, testar e exportar spritesheets de pixel art em **HTML5 Canvas** no navegador e integrá-los ao **LibreSprite portátil** (`D:\Programas\LibreSprite\libresprite.exe`).

---

## 1. Regra de Fluxo (Validação Antes de Exportar)
1. **Não crie nem invente código por conta própria** quando o usuário enviar um script: salve exatamente o código enviado pelo usuário (ajustando apenas compatibilidade se necessário) em `D:\Projetos\2D\<Nome_Do_Projeto>\<script>.js`.
2. **Abra imediatamente no navegador** via `preview.html` (`Start-Process`) para o usuário analisar as animações, camadas e quadros.
3. **Aguarde a aprovação do usuário**: somente quando o usuário confirmar que está OK e pedir para baixar/abrir no LibreSprite, gere/baixe o Sprite Sheet PNG e abra-o no **LibreSprite** (`D:\Programas\LibreSprite\libresprite.exe`).

---

## 2. Estrutura de Diretórios (Disco D:)
Seguindo a skill `use-d-drive`, todo projeto de pixel art deve ficar em:
- `D:\Projetos\2D\<Nome_Do_Projeto>\`
  - `<personagem>.js`: Script procedural ES5/Duktape com buffers RGBA, contorno automático 1px, camadas separadas e durações por frame.
  - `preview.html`: Visualizador web que executa diretamente `<personagem>.js` no navegador.
  - `*_spritesheet.png`: Sprite sheet horizontal exportado pelo visualizador para edição no LibreSprite ou uso em engines (Unity/Godot).

---

## 2. Regras de Compatibilidade (LibreSprite v1.3 + Navegador)
Ao escrever `<personagem>.js`:
1. **Evite setters inexistentes no LibreSprite v1.3**:
   - `app.activeLayerNumber` e `app.activeFrameNumber` são **somente leitura** no LibreSprite v1.3.
   - Use `sprite.totalFrames` (não `frameCount`), `sprite.layerCount`, `sprite.layer(i)` e `layer.cel(f) || layer.createCel(f)`.
2. **Finalização limpa**:
   - Chame `sprite.commit()` e `app.redraw()` ao final de `run()` (com `typeof ... === "function"` para segurança).
3. **Organização em Camadas**:
   - Separe em camadas nomeadas (ex.: `Personagem`, `Arma_*`, `Efeitos_VFX`) e configure `sprite.setFrameDuration(f, ms)` para cada quadro.

---

## 3. Visualizador Web (`preview.html`)
Sempre gere um `preview.html` junto ao script `<personagem>.js` contendo:
1. **Shim leve da API `window.app`**:
   - Simula `activeSprite`, `pixelColor.rgba(r,g,b,a)`, `command.NewLayer()`, `command.NewFrame()`, `layer(i)`, `cel(f)`, `createCel(f)`, `setFrameDuration(f, ms)`, `commit()` e `redraw()`.
   - Carrega `<script src="<personagem>.js"></script>` diretamente, sem duplicar código de desenho.
2. **Interface Pixel-Perfect (`image-rendering: pixelated`)**:
   - Palco ampliado com fundo xadrez transparente.
   - Botões de **Reproduzir/Pausar**, **&lt; Frame / Frame &gt;** e **filtros por animação** (ex.: Caminhada, Ataque, Especial, Transformação).
   - **Checkboxes por camada** para isolar corpo, arma e VFX.
   - Grade com todos os quadros clicáveis e duração em ms.
   - Botão **Baixar Sprite Sheet PNG** gerando uma tira horizontal (`W * totalFrames × H`) em PNG transparente.
3. **Abertura Imediata**:
   - Abra `preview.html` no navegador padrão (`Start-Process "D:\Projetos\2D\<Nome_Do_Projeto>\preview.html"`) ao concluir.

---

## 5. Integração com o LibreSprite Portátil (Camadas + Tags de Animação)
- **Caminho do programa**: `D:\Programas\LibreSprite\libresprite.exe`.
- **Geração direta de projeto `.ase` (sem depender do `--batch` travar em comandos de UI)**:
  - Use Node.js (`vm` + `zlib`) com o shim `window.app` para executar `<personagem>.js` e gravar diretamente o binário `.ase` (`0xA5E0`) mantendo:
    1. **Camadas separadas** (`Personagem`, `Arma_*`, `Efeitos_VFX` via chunk `0x2004`).
    2. **Tags de animação** (`0x2018`, ex.: `Caminhada`, `Corrida`, `Ataque`, `Especial_VFX`, `Transformacao`) no arquivo principal `<personagem>.ase`.
    3. **Arquivos individuais por animação** em `D:\Projetos\2D\<Nome_Do_Projeto>\animacoes\*.ase`, cada um mantendo as 3 camadas separadas.
  - Valide sempre com `libresprite.exe --batch --list-layers --list-tags <arquivo>.ase`.
- **Fluxo via Sprite Sheet PNG (alternativo)**:
  1. Baixe o Sprite Sheet PNG pelo botão **Baixar Sprite Sheet PNG** no `preview.html`.
  2. Abra no `libresprite.exe` (**File → Open** ou **File → Import Sprite Sheet**).
- **Fluxo via menu Scripts (opcional)**:
  - Copie `<personagem>.js` para `D:\Programas\LibreSprite\data\scripts\` e `%APPDATA%\LibreSprite\scripts\`.
  - No LibreSprite v1.3, o menu **Scripts** fica na **barra superior principal**, ao lado de **Help**.
