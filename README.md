# REA sem travas

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Seu agente sem travas](guia/assets/banner.jpg)](https://inematds.github.io/rea-sem-travas/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Este Ã© um guia em portuguÃªs para recriar um programa de computador do seu jeito usando trÃªs peÃ§as abertas: um harness de agente local (o **dsh**, agente de cÃ³digo da DeepSeek), um **modelo aberto "sem trava"** rodando no Ollama e o **REA**, que dÃ¡ ao agente ferramentas de engenharia reversa como o Ghidra. Serve para quem programa ou estuda e quer entender como um app funciona e fazer a prÃ³pria versÃ£o, sem depender de modelos de nuvem que Ã s vezes recusam o pedido. Tudo roda na sua mÃ¡quina: vocÃª precisa de Docker, Ollama, Node 22 e memÃ³ria para um modelo de 14 a 24 GB. Espere chegar a uns 80% do app, nÃ£o Ã  Ãºltima milha.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/rea-sem-travas/guia/**

## ðŸŽ¬ Assista ao vÃ­deo

**https://inematds.github.io/rea-sem-travas/videos/**

## As trÃªs peÃ§as

| PeÃ§a | Papel | Onde |
|---|---|---|
| **dsh** (`@deepseek-ai/dsh`) | Harness: o corpo do agente (arquivos, comandos, MCP), em container e sÃ³ em `127.0.0.1:9080` | `~/projetos/dsh-sandbox` (`./dsh local`) |
| **Modelo sem trava** | O cÃ©rebro: modelo aberto "abliterated", sem o reflexo de recusar | Ollama local, porta 11434 |
| **REA** ([morluto/rea](https://github.com/morluto/rea), MIT, ~147 mil estrelas em 12/10/2026) | Os olhos: MCP + CLI de engenharia reversa (Ghidra, Hopper, IDA, anÃ¡lise de JS/Electron) | `npx -y rea-agents@6.4.0` |

## Modelos sem trava conferidos (pÃ¡gina do Ollama, 12/10/2026)

Nenhum foi baixado nem medido nesta mÃ¡quina (disco em 98%). Confira a etiqueta **tools** na pÃ¡gina: sem ela o agente nÃ£o chama o REA.

| Comando exato | Tamanho | Recursos na pÃ¡gina |
|---|---|---|
| `ollama pull huihui_ai/Qwen3.8-abliterated:27b` | 18 GB | tools Â· thinking Â· vision |
| `ollama pull huihui_ai/Qwen3.6-abliterated:35b-a3b` | 24 GB | tools Â· thinking Â· vision |
| `ollama pull huihui_ai/glm-4.7-flash-abliterated` | 19 GB | tools Â· thinking |
| `ollama pull huihui_ai/gpt-oss-abliterated:20b` | 14 GB | tools Â· thinking |
| `ollama pull huihui_ai/qwen3-coder-abliterated:30b` | 19 GB | sem etiqueta "tools" |

Sem mÃ¡quina para isso: hÃ¡ serviÃ§os de nuvem prÃ©-pagos de terceiros, no estilo do OpenRouter (que o dsh aceita no `./dsh remoto`), que hospedam modelos sem trava com crÃ©dito de US$ 5 a 10. AÃ­ o cÃ³digo sai da sua mÃ¡quina.

## Passo a passo (resumo)

1. **Suba o harness:** `cd ~/projetos/dsh-sandbox && ./dsh local`, abra `http://127.0.0.1:9080`.
2. **Modelo:** `ollama pull huihui_ai/Qwen3.8-abliterated:27b`, acrescente o `id` em `settings.local.yaml` (com `reasoningEfforts.off: none`) e rode `./dsh local` de novo.
3. **REA:** caminho A (medido): o agente roda `npx -y rea-agents@6.4.0 analyze-javascript-application <app> --json` com `timeout`. Caminho B (nÃ£o medido): REA como MCP via `cordis.patch.yml`. BinÃ¡rio nativo pede Ghidra 12.1.x + JDK 21.
4. **Alvo:** peÃ§a um app **novo**, com nome e Ã­cone seus, que faÃ§a o que falta no original.
5. **Itere:** um ajuste por vez, testando entre eles.

Prompts para copiar e colar: [`prompts/`](prompts/). Teto de tempo/memÃ³ria para o REA: [`scripts/rea-com-timeout.sh`](scripts/rea-com-timeout.sh).

## NÃºmeros do vÃ­deo de referÃªncia (nÃ£o medidos aqui)

App de vÃ­deo do Mac refeito com outro nome e velocidade granular: ~80% num pedido sÃ³, 1Âª versÃ£o em 20 a 30 min por US$ 4, mais US$ 5 a 6 em ajustes, com modelo na nuvem. Local, o custo por pedido Ã© zero; fica a mÃ¡quina.

## Limites

- O que mora no servidor do fabricante nÃ£o vem (ex.: a biblioteca SmartArt do PowerPoint).
- Chega a ~80%, nÃ£o Ã  Ãºltima milha.
- Modelos de fronteira (Claude, Codex, Gemini) Ã s vezes recusam partes e podem fechar a porta; por isso o modelo local.

## Uso responsÃ¡vel

"Sem trava" significa o modelo nÃ£o recusar tarefas **legÃ­timas** de engenharia reversa; nÃ£o Ã© para nada ilegal.

- Use em programa que vocÃª tem e usa, para interoperabilidade e uso prÃ³prio.
- Escreva do zero, com nome, Ã­cone e visual seus. NÃ£o redistribua cÃ³digo, Ã­cones, textos ou marcas do fabricante.
- Vender cÃ³pia esbarra em direito autoral e licenÃ§a. NÃ£o quebre proteÃ§Ã£o contra cÃ³pia, licenÃ§a ou DRM.
- O REA nÃ£o Ã© sandbox: binÃ¡rio desconhecido sÃ³ em mÃ¡quina isolada.

## O que foi medido e o que nÃ£o foi

| Item | Status |
|---|---|
| dsh local + Ollama (`qwen3.8:27b`) | medido (dsh-sandbox, 08/2026) |
| REA, anÃ¡lise JS sem Ghidra | medido: 6.3.0 em 20 s (97 arquivos); 6.4.0 em 94,5 s (202 arquivos JS, pico 1,26 GB) |
| REA 6.3.0 travando em JS gigante / `rea-com-timeout.sh` | medido |
| Modelos sem trava da tabela | nÃ£o medido |
| REA como MCP dentro do dsh | nÃ£o medido |
| Ghidra nesta mÃ¡quina (sÃ³ JDK 8) | nÃ£o medido |
| Clone do QuickTime, custos e tempos do vÃ­deo | nÃ£o medido |

## Veja tambÃ©m

- Guia anterior, com a tÃ©cnica e os casos: [inematds/rea-engenharia-reversa](https://inematds.github.io/rea-engenharia-reversa/guia/)
- REA: [github.com/morluto/rea](https://github.com/morluto/rea) Â· [rea.tools](https://rea.tools/)

## LicenÃ§a

MIT. ConteÃºdo aberto e gratuito do **[INEMA.CLUB](https://inema.club)**.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>