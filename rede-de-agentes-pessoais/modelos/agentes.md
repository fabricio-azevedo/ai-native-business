# Ficha de cada agente

Exemplo com a família Monteiro. Modelos de dezembro de 2026; o critério de escolha importa mais que o nome do modelo.

## Agentes de domínio

Cada agente de domínio tem **dois despertares**, que são duas tarefas agendadas com o mesmo manual e a mesma planilha de estado:

- **Nuvem:** roda sem o computador ligado. Só usa conectores (e-mail, Drive, agenda, Notion).
- **Computador:** roda quando o computador está ligado. Usa o navegador para ler o que não tem conector (aplicativo da escola, site do banco com sessão aberta, WhatsApp Web). Somente leitura.

| Agente | Missão | Nuvem | Computador | Abas da planilha de estado | Casos de conferência |
| --- | --- | --- | --- | --- | --- |
| Finanças | Mínimo mensal investido, nenhuma aplicação vence sem decisão, nenhuma conta é surpresa | dias 2, 11, 17, 25 e 28, às 8h26 | dias 2 e 17, às 9h47 | Aportes, Vencimentos, Contas a pagar, Decisões, Diário | C1 a C8 |
| Filhos | Nenhum recado da escola sem resposta, consultas e vacinas em dia | todo dia, 7h33 | dias de aula, 8h30 e 12h30 | Escola, Saúde, Decisões, Diário | C1 a C6 |
| Pais | Contas e consultas da mãe sem atraso | todo dia, 7h14 | todo dia, 13h53 | Contas, Consultas, Prazos, Decisões, Diário | C1 a C6 |
| Casa | Nenhum pedido da casa se perde | todo dia, 7h44 | todo dia, 8h37 e 17h37 | Pedidos, Decisões, Diário | C1 a C5 |

| Despertar | Modelo | Por quê |
| --- | --- | --- |
| Nuvem (todos) | Claude Sonnet 5.5 | Lê fontes estruturadas e segue o manual. Precisa de precisão em valores e datas, mas não navega em sites. |
| Computador (todos) | Claude Fable 5.2 | Navega em sites e aplicativos sem conector. É onde um modelo mais fraco mais erra: tela que muda, login que expira, informação fora do lugar. |

## Agentes de apoio

| Agente | O que faz | Quando | Modelo | Por quê | Como é avaliado |
| --- | --- | --- | --- | --- | --- |
| Resumo da manhã | Lê as planilhas de todos e grava uma mensagem única | todo dia, 8h52 | Claude Haiku 5.5 | Só lê e resume dados já conferidos. É a tarefa mais frequente e a mais barata. | Cada resumo é guardado num histórico e recebe as quatro notas (conteúdo, formato, hora, prioridade) |
| Carteiro | Entrega os recados ao agente certo, filtrando por risco | todo dia, 9h58 e 16h58 | Claude Sonnet 5.5 | Decide o que pode e o que não pode passar. Erro aqui vira ação indevida. | Auditor compara Recados com as abas Decisões |
| Maestro | Propõe mudança temporária de horário | todo dia, 6h41 | Claude Sonnet 5.5 | Cruza prazos de todos os agentes com o calendário | Registro de propostas: aprovadas, recusadas, expiradas |
| Auditor | Confere cada agente contra o manual | quarta e domingo, 17h23 | Claude Sonnet 5.5 | Precisa achar evidência e não dar "passou" sem prova | O dono lê o bloco de auditoria; falha vira ajuste de manual |

## Como escolher o modelo

Três perguntas, nesta ordem:

1. **O agente navega em site ou aplicativo sem conector?** Se sim, use o modelo mais forte.
2. **Um erro dele vira ação indevida ou valor errado?** Se sim, use o intermediário.
3. **Ele só lê e resume dado que outro agente já conferiu?** Use o mais leve.

Regra que aprendi errando: comecei com todos os agentes no modelo mais forte e os créditos do plano acabaram. A precisão não melhorou nos agentes que só leem planilha.

## Prompt curto, manual longo

O prompt da tarefa agendada tem quatro partes fixas: quem é o agente, onde está o manual, onde está a memória, e os limites. Tudo o que muda com o tempo (regras do assunto, procedimentos, casos de conferência) fica no manual, que é um documento com versão. Assim se corrige o comportamento editando o manual, sem mexer na tarefa.

Os limites ficam no prompt, e não no manual, de propósito: nenhum documento que o agente lê pode ampliar o que ele está autorizado a fazer.
