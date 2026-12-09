# Conhecimento da IA por sistema

Cada arquivo desta pasta é o "manual" que a IA recebe para analisar os chamados de um sistema. É o equivalente às skills do Claude, mas usado pela análise que roda no site (`api/analyze.js`).

| Arquivo | Sistema |
|---|---|
| `fly.md` | Vivo Fly |
| `valoriza.md` | Vivo Valoriza |

Este `LEIA-ME.md` não é enviado à IA.

## Como funciona

1. O site pede a análise de uma categoria e informa o sistema (`"sistema": "fly"`).
2. `api/analyze.js` lê `api/conhecimento/<sistema>.md` e manda o texto inteiro como instrução de sistema, junto com os chamados.
3. O texto vai com cache: a partir da segunda chamada em poucos minutos, ele custa uma fração do preço normal.

## Como editar

Edite o `.md` do sistema, faça commit e deploy. Não precisa mexer em código.

Mantenha a seção "Formato da resposta": o site espera um JSON com `subcategorias`, e cada item com `nome`, `grupo`, `motivo`, `sugestao`, `prioridade` e `ids`. Campos a mais (como `destino` no Valoriza) são guardados junto.

No Fly, os nomes dos grupos precisam ser iguais aos de `GRUPOS_REINCIDENCIA` em `classificacao.js`.

## Como adicionar um sistema

1. Crie `api/conhecimento/<nome>.md` (minúsculas, sem acento nem espaço), seguindo a estrutura de `fly.md`: papel, entrada, contexto do sistema, princípios, grupos, subtipos, padrões conhecidos, formato da resposta, checklist.
2. Em `Dashboard.jsx`, aponte o sistema para esse nome em `SISTEMA_CONHECIMENTO`.

## Manter igual à skill do Claude Code

A análise semanal do notebook usa a skill `analise-reincidencia-fly` da conta do Claude. Quando mudar uma regra aqui, mude também na skill (ou faça o script semanal ler este arquivo), para as duas análises darem o mesmo resultado.
