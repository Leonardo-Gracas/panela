# Declaração de uso de ferramentas de inteligência artificial

## Ferramenta utilizada

Claude (Anthropic), via interface de chat.

## Etapas em que foi usada

| Etapa | Uso | Grau de supervisão |
|---|---|---|
| Projeto do escopo da linguagem | discussão das famílias de quantidade e das consequências de escopo e repetição | Alto, apenas relatado à IA. |
| Especificação (`docs/especificacao.md`) | Elucidação dos objetivos do projeto | Médio: Claude gerou e os integrantes revisaram |
| Implementação (léxico, sintático, semântica, execução) | Claude Code gerou lexer, parser, semântica e interpretador a partir da especificação discutida pela equipe | Médio: a equipe leu cada módulo, rodou os testes e alterou X e Y |
| Testes automatizados | Geração de testes específicos e reconhecimento de limitações | Baixo: Testes regulados e implementados pela IA. Os integrantes validaram a execução. |
| Escrita do artigo | Geração do artigo proposto | Alto: Leitura e validação dos integrantes. |