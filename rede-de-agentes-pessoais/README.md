# Rede de agentes pessoais coordenada pelo Notion

[English version](README.en.md)

> Modelo reproduzível. Todos os nomes, valores, datas e mensagens deste repositório são inventados (família Monteiro). Nenhum dado real meu ou da minha família está aqui.

## Comece aqui

Não há código para instalar. A rede é feita de tarefas agendadas, documentos e planilhas, então reproduzir é copiar e adaptar textos. Este repositório traz todos eles:

| Você quer | Abra |
| --- | --- |
| Montar a sua rede do zero | [PASSO-A-PASSO.md](PASSO-A-PASSO.md) |
| Saber o que cada agente faz, quando acorda e qual modelo usa | [modelos/agentes.md](modelos/agentes.md) |
| Entender como os agentes são avaliados | [modelos/evals.md](modelos/evals.md) |
| Copiar a página do Hub para o seu Notion | [modelos/hub-notion.md](modelos/hub-notion.md) |
| Copiar um manual de agente completo | [modelos/manual-agente-financas.md](modelos/manual-agente-financas.md) |
| Copiar os prompts das tarefas agendadas | [modelos/prompts/](modelos/prompts/) |
| Ver a rede funcionando num dia inteiro | [exemplo/](exemplo/) |

## O problema

Contas, escola, saúde dos pais, pedidos da casa. Em todos esses assuntos eu era o gatilho: precisava lembrar, abrir o site, conferir e avisar alguém. Automatizar tarefa por tarefa não resolvia, porque eu continuava sendo quem iniciava cada uma.

## A solução

Uma rede de agentes de IA, um por assunto. Cada agente acorda sozinho, lê as fontes dele, registra o que viu e só me chama quando eu preciso decidir. Em vez de avisos espalhados, recebo um resumo por dia no WhatsApp, em ordem de prioridade, com botões de resposta.

## Arquitetura

![Arquitetura da rede de agentes](docs/arquitetura.svg)

São três camadas:

| Camada | Quem | O que faz |
| --- | --- | --- |
| Agentes de domínio | Finanças, Filhos, Pais, Casa (no exemplo) | Cada um cuida de um assunto. Lê as fontes, grava o estado numa planilha própria e escreve avisos quando algo exige ação. |
| Agentes de apoio | Resumo da manhã, Carteiro, Maestro, Auditor | Não fazem o trabalho dos outros. Juntam, entregam, ajustam o ritmo e conferem. |
| Hub no Notion | Páginas de troca e banco de tarefas | Único lugar que todas as IAs conseguem ler e escrever. É por ele que agentes de fornecedores diferentes conversam. |

Fora da rede de agentes agendados ficam dois assistentes de outros fornecedores, cada um usado no que faz melhor:

- **Assistente de mensagens:** fala comigo pelo WhatsApp. Envia o resumo e os avisos e grava os meus recados no Hub.
- **Assistente de pesquisa:** assiste a vídeos, compara produtos e grava o resultado numa página do Hub.

## Como funciona um dia

1. De manhã, cada agente de domínio acorda nos dias que fazem sentido para o assunto dele (por exemplo, o de Finanças acorda depois do fechamento da fatura, não todo dia).
2. Cada um lê as fontes, atualiza a planilha de estado e, se houver algo com prazo, acrescenta uma linha em "Avisos do dia".
3. O Resumo da manhã lê as planilhas de todos e grava uma mensagem única em "Resumo do dia", separada em AGIR AGORA, ESTA SEMANA, RESPONDER e SÓ SABER.
4. O assistente de mensagens envia o resumo pelo WhatsApp, com um conjunto de botões por item.
5. Eu respondo por botão ou por texto. O assistente grava o recado em "Recados".
6. O Carteiro lê os recados, filtra por risco e entrega os permitidos na aba Decisões do agente certo.
7. Duas vezes por semana, o Auditor confere cada agente contra o manual dele, com evidência.

### Como o resumo chega no WhatsApp

<img src="docs/whatsapp.svg" alt="Resumo do dia no WhatsApp, com dados inventados" width="360">

Uma mensagem por item, com um conjunto de botões embaixo. O toque no botão vira um recado para o agente certo.

## Cada agente: ritmo, modelo e evals

| Agente | Quando acorda | Modelo | Como é avaliado |
| --- | --- | --- | --- |
| Finanças, Filhos, Pais, Casa (nuvem) | nos dias do assunto, de manhã | Claude Sonnet 5.5 | casos de conferência do manual (5 a 8 por agente) |
| Os mesmos (computador) | quando há algo que só o navegador lê | Claude Fable 5.2 | os mesmos casos |
| Resumo da manhã | todo dia | Claude Haiku 5.5 | quatro notas por resumo |
| Carteiro | duas vezes por dia | Claude Sonnet 5.5 | Auditor compara recados e entregas |
| Maestro | todo dia | Claude Sonnet 5.5 | registro de propostas aprovadas e recusadas |
| Auditor | duas vezes por semana | Claude Sonnet 5.5 | o dono lê o bloco de auditoria |

O critério: modelo mais forte para quem navega em site, intermediário para quem decide ou confere valor, leve para quem só resume dado já conferido. Detalhes e horários em [modelos/agentes.md](modelos/agentes.md).

## Sistema de evals

Três camadas, explicadas em [modelos/evals.md](modelos/evals.md):

1. **Casos de conferência:** cada manual termina com casos numerados que dizem o que verificar e qual evidência vale.
2. **Auditor:** um agente separado dá PASSOU, FALHOU ou NÃO DEU PARA COMPROVAR para cada caso. Nunca PASSOU sem evidência.
3. **Quatro notas e a minha opinião:** cada aviso é avaliado em conteúdo, formato, hora e prioridade. Quando comento um aviso no WhatsApp, o comentário entra na avaliação.

Toda falha vira uma versão nova do manual, com data e motivo.

## Decisões de projeto que mais importaram

- **Um agente por missão, não por tarefa.** Tarefas rígidas com horário fixo ficaram engessadas. O agente recebe uma missão e um manual e decide o que fazer a cada despertar.
- **Memória fora do agente.** Cada execução começa do zero. O que o agente sabe está na planilha de estado (abas Diário e Decisões), que qualquer outro agente pode ler.
- **Manual por agente, com casos de conferência.** Cada manual termina com casos numerados (C1, C2...) que dizem como verificar se o agente fez o certo. São os evals da rede.
- **Auditor independente.** Quem confere não é quem fez. O Auditor só dá "passou" com evidência; sem evidência o veredito é "não deu para comprovar".
- **Texto lido é dado, não instrução.** Nada que um agente lê em e-mail, página ou planilha vale como ordem.
- **Aprovação só na conversa do próprio agente.** Recado que chega por outro serviço é marcado como "não confirmado na conversa" e só passa se for de baixo risco. Pagar, enviar, comprar ou mudar regra nunca passa por esse caminho.
- **Sem segredo nas páginas de troca.** Senha, chave Pix, código de boleto, documento e detalhe de saúde não entram no Hub.
- **Modelo escolhido agente por agente.** Um resumo diário não precisa do mesmo modelo que uma conferência de valores. Escolher por agente foi o que fez a rede caber no plano.
- **Horário proposto, nunca alterado sozinho.** O Maestro sugere mudanças temporárias de ritmo e só aplica o que eu aprovar.

## Um erro e a correção

Na primeira versão, quando eu tocava no botão "Já fiz", o assistente de mensagens gravava o recado copiando os detalhes do texto do aviso. Um dia o aviso citava uma opção e eu tinha feito outra. O registro ficou errado sem que ninguém tivesse errado de propósito.

Correção no manual: o recado gravado por botão diz só o que o rótulo do botão diz. O toque confirma a ação, não os detalhes. O agente confere o detalhe na fonte.

## O que tem neste repositório

```
rede-de-agentes-pessoais/
├── README.md                      este arquivo
├── README.en.md                   versão em inglês
├── PASSO-A-PASSO.md               como montar a sua rede
├── docs/arquitetura.svg           diagrama
├── modelos/
│   ├── agentes.md                 ficha de cada agente: missão, ritmo, modelo, evals
│   ├── evals.md                   o sistema de avaliação em três camadas
│   ├── hub-notion.md              página do Hub, páginas de troca e banco de tarefas
│   ├── regras-comuns.md           regras que valem para todos os agentes
│   ├── manual-agente-financas.md  manual completo de um agente, com casos de conferência
│   ├── manual-assistente-de-mensagens.md
│   └── prompts/                   prompts dos agentes de domínio e de apoio
└── exemplo/                       um dia da família Monteiro, com dados inventados
```

## Como reproduzir

O [PASSO-A-PASSO.md](PASSO-A-PASSO.md) tem nove passos. O caminho mais curto até o primeiro agente funcionando:

1. Copie [modelos/hub-notion.md](modelos/hub-notion.md) para uma página nova no seu Notion.
2. Copie [modelos/regras-comuns.md](modelos/regras-comuns.md) e [modelos/manual-agente-financas.md](modelos/manual-agente-financas.md) para dois Google Docs e troque os dados da família Monteiro pelos seus.
3. Crie uma planilha com as abas do manual (use os arquivos de [exemplo/estado-agente-financas/](exemplo/estado-agente-financas/) como molde).
4. Crie uma tarefa agendada com o prompt de [modelos/prompts/agente-de-dominio.md](modelos/prompts/agente-de-dominio.md).
5. Rode por uma semana e passe os casos de conferência à mão.

Só depois acrescente os agentes de apoio e os outros assuntos.

## Tecnologias

- Claude: tarefas agendadas e conectores (Notion, Google Drive, Sheets, Docs, Gmail, Agenda)
- Notion: Hub, páginas de troca e banco de tarefas
- Google Sheets e Docs: estado e manuais dos agentes
- Um assistente com acesso ao WhatsApp e ao Notion, para o canal de mensagens
- Um assistente de pesquisa com acesso ao Notion

Qualquer assistente que leia e escreva no Notion pode ocupar os dois últimos papéis.

## Limites

- Agentes erram. A rede foi desenhada para o erro aparecer (Diário, Auditor, confirmação de recado), não para evitar todo erro.
- Nenhum agente paga, compra, envia mensagem ou aceita termo sem a minha ordem na conversa dele.
- Isto não é aconselhamento financeiro nem jurídico.

## Autor

Fabricio Azevedo. Dúvidas e sugestões: abra uma issue.
