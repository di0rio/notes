---
title: 61 mil tokens antes da primeira palavra: o que o facet corta
description: o terminal manda ao modelo prompt de programação, MCP, plugins e lista de skills em todo turno, até num "oi". como medi isso e o que o facet tira do caminho sem perder o que importa
date: 2026-12-14
---

# 61 mil tokens antes da primeira palavra: o que o facet corta

## tl;dr

plano de assinatura (Claude Max, ChatGPT Plus, Google AI Pro) não cobra por token, mas tem limite. e o modelo recebe o **contexto inteiro** em todo turno, não só o que você digitou. no meu terminal, com a minha config, isso dava **~61.500 tokens antes da primeira palavra da conversa**. o [facet](https://facet.di0rio.dev), o app que eu fiz pra usar vários agentes numa janela só, roda a CLI oficial de cada um e corta o que não é usado: no modo Chat o contexto fixo caiu pra **~1.900 tokens**, e no modo Código uma tarefa grande custou **US$ 0,53 contra US$ 1,28** do terminal.

## o que vai junto com a sua pergunta

toda mensagem leva junto:

- o system prompt da ferramenta. o do Claude Code é longo, porque é feito pra programar;
- a descrição de cada ferramenta disponível (Bash, Edit, Read e o resto);
- tudo que tá na sua config global: plugins, servidores MCP, a lista de skills, os subagentes.

o cache de prompt ajuda, porque do segundo turno em diante esse bloco é lido do cache. só que a leitura do cache também conta no limite do plano. numa conversa de 30 turnos, só o contexto fixo dá **~1,8 milhão de tokens relidos** no terminal.

pra uma conversa, quase nada disso é usado. pra programar, as ferramentas são necessárias, mas o resto da config geralmente não.

## por que não chamar a API direto

o jeito óbvio de controlar o contexto seria chamar a API e montar o prompt na mão. não dá: desde fevereiro de 2026, os termos da Anthropic dizem que o login dos planos Free/Pro/Max só pode ser usado no Claude Code e no Claude.ai.

então o facet roda a CLI oficial como processo filho (`claude -p` com `stream-json`; os outros agentes por ACP) e controla o contexto **pelos flags da própria CLI**. quem usa o plano é sempre a ferramenta oficial.

## modo Chat: tirar quase tudo

Claude CLI real, Opus, prompts curtos. "gravado" e "lido" são tokens de cache:

| | terminal (`claude`) | facet, modo Chat |
| --- | --- | --- |
| 1º turno, gravado | 61.470 | 1.862 |
| 2º turno, lido | 61.470 | 1.190 |
| reiniciar com `--resume`, regravado | 29.853 | 19 |
| custo do 1º turno, em preço de API | US$ 0,487 | US$ 0,016 |

o que o facet passa pro `claude` no Chat:

```text
--strict-mcp-config --setting-sources project --disable-slash-commands --tools ""
```

ou seja: sem config global, sem ferramentas de código e com um system prompt curto e fixo no lugar do de programação. e o prompt não muda de um turno pro outro, pra o cache nunca ser jogado fora.

## modo Código: cortar só o que pesa à toa

aqui as ferramentas são necessárias, então a comparação é justa: o mesmo Claude, as mesmas ferramentas de código, o mesmo repositório. o que o "Código enxuto" corta, lido do evento `init` do Claude:

| | config padrão | Código enxuto |
| --- | --- | --- |
| ferramentas | 59 | 30 |
| servidores MCP | 5 | 0 (você escolhe quais entram) |
| skills listadas no contexto | 115 | 22 |
| plugins | 7 | 4 |

continuam lá todas as ferramentas de código, o `CLAUDE.md` do projeto e o global, os subagentes e as skills, que entram quando você chama com `/` em vez de ficarem listadas em todo turno.

numa tarefa grande (Sonnet, três prompts: refatorar em módulos, criar 4 comandos com testes, adicionar filtros e revisar):

| jeito de rodar | custo | terminou? |
| --- | --- | --- |
| terminal, config padrão | US$ 1,28 | não, um subagente ainda rodava |
| facet, com subagentes | US$ 0,74 | não, idem |
| facet, sem subagentes | **US$ 0,53** | sim, 20 testes passando |

a diferença entre as duas linhas do facet vem dos subagentes: cada um começa do zero e grava o próprio prompt e as ferramentas no cache de novo (um só gravou de 41 a 66 mil tokens). mesmo assim deixei ligado por padrão, porque com o subagente num modelo mais barato ele compensa. quem quiser economizar desliga nas configurações.

## a saída do comando também é contexto

quando o agente roda um comando, a saída inteira vira contexto. o facet traz embutido o [rtk-oss](https://github.com/rtk-ai/rtk), que resume a saída antes de o modelo ler. um `git status` num repo novo vira duas linhas:

```text
* No commits yet on master
?? a.txt
```

## o que eu aprendi

- **o custo tá onde ninguém olha.** o que você digita é pouco perto do contexto fixo, relido em todo turno;
- **medir com o `usage` do próprio modelo.** todos os números aqui vêm do stream-json e dos transcripts do Claude, não de estimativa. e eles dependem da config de cada um: quem tem menos plugins e MCP vê uma diferença menor;
- **o cache é aliado só se o prompt não muda.** qualquer coisa que varie no começo do prompt (data, hora, um contador) joga o cache fora a cada turno.

o método completo e os números dos outros agentes tão no [`docs/COMPARATIVO.md`](https://github.com/di0rio/facet/blob/main/docs/COMPARATIVO.md) do repositório.
