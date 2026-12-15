---
name: executar-instrucoes-gemini
description: >-
  Ative esta skill quando o usuário enviar ou colar instruções detalhadas (por
  exemplo, geradas no Gemini pelo navegador em esforço alto) e pedir para
  analisá-las e executá-las passo a passo.
---

# Analisar e Executar Instruções

Esta skill padroniza a análise e a execução fiel de instruções detalhadas enviadas pelo usuário (como especificações, planos ou prompts gerados no Gemini via navegador em esforço alto).

## Fluxo de Execução

1. **Analisar e Decompor**
   - Leia todo o bloco de instruções recebido sem pular requisitos.
   - Identifique: objetivo principal, escopo, arquivos ou diretórios alvo (respeitando o disco `D:\` quando aplicável), dependências, restrições e entregáveis esperados.

2. **Validar Lacunas antes de Agir**
   - Verifique se há informações faltando, caminhos inexistentes ou decisões ambíguas.
   - Se algo crítico estiver indefinido, faça uma pergunta curta e objetiva antes de adivinhar. Caso contrário, prossiga imediatamente.

3. **Estruturar o Plano**
   - Se a tarefa tiver 3 ou mais etapas distintas, organize a lista ordenada de passos (usando `update_steps`) para acompanhar o progresso.
   - Reutilize ferramentas, scripts e skills existentes no ambiente em vez de duplicar lógica.

4. **Executar Fielmente**
   - Cumpra cada item especificado nas instruções na ordem lógica correta.
   - Mantenha código, comentários e configurações existentes intactos fora do escopo pedido.

5. **Verificar e Reportar**
   - Valide o resultado real (rodando testes, builds, comandos de verificação ou checando os arquivos gerados).
   - Responda em português de forma concisa, listando apenas o que foi observado e verificado, com links clicáveis para os arquivos criados ou alterados.
