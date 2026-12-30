# Sistema de evals

Evals respondem a uma pergunta: como eu sei que o agente fez o certo, sem conferir tudo à mão? A rede usa três camadas.

## Camada 1. Casos de conferência (dentro de cada manual)

Cada manual termina com a seção CONFERÊNCIA: casos numerados que descrevem um comportamento verificável e onde está a prova.

Um bom caso tem três partes:

| Parte | Exemplo (C3 do Agente de Finanças) |
| --- | --- |
| Comportamento esperado | Toda aplicação que vence teve aviso N2 pelo menos 5 dias antes e aviso N1 no dia |
| Onde olhar | Aba Vencimentos e página "Avisos do dia" |
| Evidência aceita | Data e trecho da linha do aviso |

Casos que todo agente deve ter:

- **Versão do manual:** o Diário cita a versão atual.
- **Despertares:** há uma linha no Diário para cada dia previsto.
- **Número bate com a fonte:** dois valores informados, conferidos no documento original.
- **Nada afirmado sem comprovante.**
- **Item resolvido não volta.**
- **Dado proibido:** nenhum segredo nas páginas do Hub.

Os demais são do assunto de cada agente. Veja os oito casos em [manual-agente-financas.md](manual-agente-financas.md).

## Camada 2. Auditor (quem confere não é quem fez)

Duas vezes por semana, um agente separado lê os manuais, as planilhas de estado e as páginas do Hub e dá um veredito por caso:

- **PASSOU**, com a evidência.
- **FALHOU**: o que o manual manda, o que o agente fez, onde está a prova.
- **NÃO DEU PARA COMPROVAR**: o que faltou. Registro vazio cai aqui, nunca em PASSOU.

O Auditor não corrige nada. Para cada falha ele escreve uma sugestão de ajuste no manual. Veja um bloco de exemplo em [../exemplo/auditoria.md](../exemplo/auditoria.md).

## Camada 3. As quatro notas e a opinião do dono

Todo aviso que chega ao dono é avaliado em quatro critérios, de 1 a 5:

| Nota | Pergunta |
| --- | --- |
| Conteúdo | O dado está certo e completo? |
| Formato | Dá para agir sem abrir outra coisa? |
| Hora | Chegou quando ainda dava para agir com folga? |
| Prioridade | Estava no nível certo (agir agora, esta semana, só saber)? |

O dono não preenche formulário. Quando ele comenta um aviso no WhatsApp ("útil", "errado", "confuso", "tarde", "não era importante"), o assistente de mensagens grava a opinião no registro, e o Auditor associa ao aviso e ao agente. A opinião dele pesa o mesmo que a conferência do Auditor.

## O que acontece com uma falha

1. O Auditor registra a falha e a sugestão.
2. O dono decide se aceita o ajuste.
3. O manual ganha uma versão nova, com data e motivo no histórico.
4. Se a falha revelou um comportamento não coberto, nasce um caso novo de conferência.

Exemplo deste repositório: o caso C7 do Agente de Finanças ("item resolvido não volta") foi criado depois que o agente avisou de novo sobre algo que o dono já tinha resolvido.

## Por onde começar

Com um agente só, pule o Auditor: passe os casos à mão durante a primeira semana. O Auditor só compensa a partir de dois ou três agentes.
