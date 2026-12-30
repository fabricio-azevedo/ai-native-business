# Passo a passo: como montar a sua rede

Tempo estimado: uma tarde para o primeiro agente funcionar, uma semana de observação antes de acrescentar o segundo.

## Antes de começar

Você precisa de:

- Um assistente de IA com tarefas agendadas e conectores para Notion e Google Drive (aqui, o Claude).
- Uma conta no Notion.
- Uma conta no Google Drive.
- Opcional: um segundo assistente com acesso ao WhatsApp e ao Notion, para o canal de mensagens. Sem ele, a rede funciona com as notificações do próprio assistente.

## Passo 1. Liste os assuntos em que você é o gatilho

Escreva tudo o que só acontece porque você lembra. Agrupe por assunto, não por tarefa. Exemplo da família Monteiro:

| Assunto | O que entra |
| --- | --- |
| Finanças | fatura do cartão, aplicações que vencem, aporte mensal |
| Filhos | recados da escola, consultas, vacinas |
| Pais | contas e consultas da mãe |
| Casa | pedidos de compra e de conserto |

Cada assunto vira um agente. Comece por um só, o que mais dói.

## Passo 2. Monte o Hub no Notion

Crie a página "Hub de Agentes" seguindo [modelos/hub-notion.md](modelos/hub-notion.md). Ela tem:

- o quadro "Quem faz o quê";
- o protocolo de tarefas;
- quatro páginas de troca: Resumo do dia, Avisos do dia, Recados, Pesquisas;
- o banco "Tarefas entre agentes".

Conecte o Notion a cada assistente que vai participar.

## Passo 3. Escreva as regras comuns

Copie [modelos/regras-comuns.md](modelos/regras-comuns.md) para um Google Doc numa pasta "Agentes - manuais". Ajuste a seção de prioridade ao que é urgente na sua vida. Todos os agentes leem esse documento antes de agir.

## Passo 4. Escreva o manual do primeiro agente

Use [modelos/manual-agente-financas.md](modelos/manual-agente-financas.md) como molde. O manual responde a seis perguntas:

1. Qual é a missão?
2. Quais fontes o agente lê?
3. Quando ele deve agir e quando deve ficar em silêncio?
4. O que ele nunca faz?
5. Onde ele grava o estado?
6. Como conferir se ele fez certo? (os casos C1, C2...)

Não pule a sexta. Sem casos de conferência você não tem como saber se o agente está funcionando.

## Passo 5. Crie a planilha de estado

Uma planilha por agente, com pelo menos duas abas fixas:

- **Diário:** uma linha por despertar (data, versão do manual lida, o que leu, o que fez).
- **Decisões:** o que você disse ao agente e os recados entregues pelo Carteiro. O agente lê esta aba primeiro.

As outras abas dependem do assunto. Veja [exemplo/estado-agente-financas/](exemplo/estado-agente-financas/).

## Passo 6. Agende o agente

Crie a tarefa agendada com o prompt de [modelos/prompts/agente-de-dominio.md](modelos/prompts/agente-de-dominio.md), preenchendo os campos entre colchetes.

- Escolha os dias pelo calendário do assunto, não "todo dia". O agente de Finanças do exemplo acorda nos dias 2, 11, 17, 25 e 28.
- Escolha o modelo pelas três perguntas de [modelos/agentes.md](modelos/agentes.md): navega em site, decide ou confere valor, ou só resume.
- Se o assunto tem fonte sem conector (aplicativo da escola, site do banco), crie um segundo despertar no computador, com o mesmo prompt.

## Passo 7. Rode por uma semana e confira

Abra o Diário todos os dias. Passe os casos de conferência do manual, um por um (veja [modelos/evals.md](modelos/evals.md)). Corrija o manual, não o agente: cada correção vira uma versão nova, com a data e o motivo no histórico.

## Passo 8. Acrescente os agentes de apoio

Só depois que o primeiro agente estiver estável. Nesta ordem:

1. **Resumo da manhã** ([prompt](modelos/prompts/resumo-da-manha.md)): passa a valer a pena a partir de dois agentes.
2. **Assistente de mensagens** ([manual](modelos/manual-assistente-de-mensagens.md)): leva o resumo ao WhatsApp e grava os seus recados.
3. **Carteiro** ([prompt](modelos/prompts/carteiro.md)): entrega os recados aos agentes, filtrando por risco.
4. **Auditor** ([prompt](modelos/prompts/auditor.md)): confere todos contra os manuais.
5. **Maestro** ([prompt](modelos/prompts/maestro.md)): propõe ajustes de horário. É o último porque depende de histórico.

## Passo 9. Acrescente os outros agentes de domínio, um por vez

Repita os passos 4 a 7 para cada assunto. Valide cada um antes de ativar o próximo.

## Erros comuns

- **Criar todos os agentes de uma vez.** Você não consegue conferir nenhum.
- **Usar o mesmo modelo para todos.** O consumo estoura e a precisão não melhora onde importa.
- **Dar horário fixo diário a tudo.** O agente passa a acordar sem ter o que fazer.
- **Deixar um agente aprovar o que chega por outro serviço.** Aprovação só vale dita por você na conversa dele.
- **Guardar o estado só na conversa.** A próxima execução começa do zero.
