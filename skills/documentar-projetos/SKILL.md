---
name: documentar-projetos
description: >-
  Sempre que uma tarefa de criação, edição ou configuração for concluída em um projeto,
  registra automaticamente o que foi feito em um único arquivo Markdown (README.md)
  na raiz do próprio projeto, com histórico versionado (v1, v2, v3...) e formatação
  compatível com Obsidian (obsidian-markdown), 100% offline e sem duplicar arquivos.
---

# Skill: Documentar Projetos (Versionado + Obsidian Offline)

Sempre que você concluir qualquer pedido ou tarefa envolvendo criação, modificação, correção ou configuração em um projeto (ex.: modelo 3D, jogo Unity, aplicativo Flutter/Python, plugin, automação), registre o histórico detalhado e os entregáveis em Markdown no diretório raiz do próprio projeto, compatível com o Obsidian.

## Regras

1. **Local Único de Salvamento (Sem Acúmulo)**:
   - Salve a documentação **exclusivamente** no `README.md` na raiz do projeto específico.
   - **Nunca** duplique ou crie cópias extras em `C:\Users\alexa\Documents\Obsidian Vault` ou em outras pastas externas do computador.
   - Operação **100% local/offline** (sem sincronização ou envio online).
2. **Padrão Obsidian (`obsidian-markdown`)**:
   - Inclua frontmatter YAML limpo no topo do `README.md` (`title`, `version`, `updated`, `tags`, `status`) para leitura nativa no Obsidian caso a pasta do projeto seja aberta nele.
   - Use formatação compatível com Obsidian (listas, callouts quando útil e referências claras aos arquivos locais).
   - Se precisar acionar recursos do Obsidian localmente, utilize apenas o plugin local (`obsidian-cli` / `obsidian-markdown`), nunca serviços online.
3. **Versionamento Sequencial (`v1`, `v2`, `v3`, ...)**:
   - A primeira documentação de um projeto inicia como **`v1`**.
   - A cada nova tarefa, pedido, alteração, correção ou adição no projeto, **incremente a versão** sequencialmente (`v2`, `v3`, `v4`, ...).
   - Indique claramente a **Versão Atual** no topo do `README.md` e no frontmatter.
   - **Nunca apague versões anteriores**: mantenha o histórico completo de cada versão em ordem cronológica.
4. **Estrutura Obrigatória do `README.md`**:
   - **Frontmatter YAML** (para Obsidian).
   - **Resumo do projeto** e objetivo.
   - **Versão Atual** (ex.: `v1`, `v2`, `v3`).
   - **Histórico de Versões** (`### v1 — <Data>`, `### v2 — <Data>`, ...), contendo para cada versão:
     - O que foi criado, alterado, configurado ou corrigido (lista detalhada e objetiva).
     - Arquivos gerados ou modificados com caminhos completos.
   - **Arquivos / Estrutura Principal** do projeto.
   - **Como usar / abrir** (atalhos, comandos de build/execução ou dependências).
5. **Atualização Contínua**:
   - Quando uma nova tarefa alterar um projeto existente que já possui `README.md`, leia a última versão registrada (`vN`) e adicione a nova entrada (`vN+1`) no mesmo arquivo.
