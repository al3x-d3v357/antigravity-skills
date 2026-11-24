---
name: documentar-projetos
description: >-
  Sempre que uma tarefa de criação, edição ou configuração de projeto for concluída,
  registra automaticamente o que foi feito em um arquivo Markdown (README.md)
  com histórico versionado (v1, v2, v3...) diretamente dentro do diretório raiz
  do projeto específico.
---

# Skill: Documentar Projetos (Versionado)

Sempre que você concluir uma tarefa envolvendo criação, modificação ou configuração de um projeto (ex.: modelo 3D, jogo Unity, aplicativo Flutter/Python, plugin, automação), registre o histórico detalhado e os entregáveis em Markdown no diretório raiz do próprio projeto.

## Regras

1. **Local de Salvamento**:
   - Salve a documentação diretamente no diretório raiz do projeto específico (`README.md`), nunca em pastas externas como `C:\Users\alexa\Documents\`.
2. **Versionamento Sequencial (`v1`, `v2`, `v3`, ...)**:
   - A primeira documentação de um projeto inicia como **`v1`**.
   - A cada nova tarefa, alteração, correção ou adição no projeto, **incremente a versão** sequencialmente (`v2`, `v3`, `v4`, ...).
   - Indique claramente a **Versão Atual** no topo do `README.md`.
   - **Nunca apague versões anteriores**: mantenha o histórico completo de cada versão em ordem cronológica.
3. **Estrutura Obrigatória do `README.md`**:
   - **Resumo do projeto** e objetivo.
   - **Versão Atual** (ex.: `v1`, `v2`, `v3`).
   - **Histórico de Versões** (`### v1 — <Data>`, `### v2 — <Data>`, ...), contendo para cada versão:
     - O que foi criado, alterado ou corrigido (lista detalhada e objetiva).
     - Arquivos gerados ou modificados com caminhos completos.
   - **Arquivos / Estrutura Principal** do projeto.
   - **Como usar / abrir** (atalhos, comandos de build/execução ou dependências).
4. **Atualização Contínua**:
   - Quando uma nova tarefa alterar um projeto existente que já possui `README.md`, leia a última versão registrada (`vN`) e adicione a nova entrada (`vN+1`) no mesmo arquivo.
