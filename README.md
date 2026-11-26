ï»¿# REA sem travas

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Seu agente sem travas](guia/assets/banner.jpg)](https://inematds.github.io/rea-sem-travas/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Este êÂ© um guia em portuguêÂªs para recriar um programa de computador do seu jeito usando trêÂªs peêÂ§as abertas: um harness de agente local (o **dsh**, agente de cêÂ³digo da DeepSeek), um **modelo aberto "sem trava"** rodando no Ollama e o **REA**, que dêÂ¡ ao agente ferramentas de engenharia reversa como o Ghidra. Serve para quem programa ou estuda e quer entender como um app funciona e fazer a prêÂ³pria versêÂ£o, sem depender de modelos de nuvem que êÂ s vezes recusam o pedido. Tudo roda na sua mêÂ¡quina: vocêÂª precisa de Docker, Ollama, Node 22 e memêÂ³ria para um modelo de 14 a 24 GB. Espere chegar a uns 80% do app, nêÂ£o êÂ  êÂºltima milha.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/rea-sem-travas/guia/**

## ê°Å¸Å½Â¬ Assista ao vêÂ­deo

**https://inematds.github.io/rea-sem-travas/videos/**

## As trêÂªs peêÂ§as

| PeêÂ§a | Papel | Onde |
|---|---|---|
| **dsh** (`@deepseek-ai/dsh`) | Harness: o corpo do agente (arquivos, comandos, MCP), em container e sêÂ³ em `127.0.0.1:9080` | `~/projetos/dsh-sandbox` (`./dsh local`) |
| **Modelo sem trava** | O cêÂ©rebro: modelo aberto "abliterated", sem o reflexo de recusar | Ollama local, porta 11434 |
| **REA** ([morluto/rea](https://github.com/morluto/rea), MIT, ~147 mil estrelas em 12/10/2026) | Os olhos: MCP + CLI de engenharia reversa (Ghidra, Hopper, IDA, anêÂ¡lise de JS/Electron) | `npx -y rea-agents@6.4.0` |

## Modelos sem trava conferidos (pêÂ¡gina do Ollama, 12/10/2026)

Nenhum foi baixado nem medido nesta mêÂ¡quina (disco em 98%). Confira a etiqueta **tools** na pêÂ¡gina: sem ela o agente nêÂ£o chama o REA.

| Comando exato | Tamanho | Recursos na pêÂ¡gina |
|---|---|---|
| `ollama pull huihui_ai/Qwen3.8-abliterated:27b` | 18 GB | tools êÂ· thinking êÂ· vision |
| `ollama pull huihui_ai/Qwen3.6-abliterated:35b-a3b` | 24 GB | tools êÂ· thinking êÂ· vision |
| `ollama pull huihui_ai/glm-4.7-flash-abliterated` | 19 GB | tools êÂ· thinking |
| `ollama pull huihui_ai/gpt-oss-abliterated:20b` | 14 GB | tools êÂ· thinking |
| `ollama pull huihui_ai/qwen3-coder-abliterated:30b` | 19 GB | sem etiqueta "tools" |

Sem mêÂ¡quina para isso: hêÂ¡ serviêÂ§os de nuvem prêÂ©-pagos de terceiros, no estilo do OpenRouter (que o dsh aceita no `./dsh remoto`), que hospedam modelos sem trava com crêÂ©dito de US$ 5 a 10. AêÂ­ o cêÂ³digo sai da sua mêÂ¡quina.

## Passo a passo (resumo)

1. **Suba o harness:** `cd ~/projetos/dsh-sandbox && ./dsh local`, abra `http://127.0.0.1:9080`.
2. **Modelo:** `ollama pull huihui_ai/Qwen3.8-abliterated:27b`, acrescente o `id` em `settings.local.yaml` (com `reasoningEfforts.off: none`) e rode `./dsh local` de novo.
3. **REA:** caminho A (medido): o agente roda `npx -y rea-agents@6.4.0 analyze-javascript-application <app> --json` com `timeout`. Caminho B (nêÂ£o medido): REA como MCP via `cordis.patch.yml`. BinêÂ¡rio nativo pede Ghidra 12.1.x + JDK 21.
4. **Alvo:** peêÂ§a um app **novo**, com nome e êÂ­cone seus, que faêÂ§a o que falta no original.
5. **Itere:** um ajuste por vez, testando entre eles.

Prompts para copiar e colar: [`prompts/`](prompts/). Teto de tempo/memêÂ³ria para o REA: [`scripts/rea-com-timeout.sh`](scripts/rea-com-timeout.sh).

## NêÂºmeros do vêÂ­deo de referêÂªncia (nêÂ£o medidos aqui)

App de vêÂ­deo do Mac refeito com outro nome e velocidade granular: ~80% num pedido sêÂ³, 1êÂª versêÂ£o em 20 a 30 min por US$ 4, mais US$ 5 a 6 em ajustes, com modelo na nuvem. Local, o custo por pedido êÂ© zero; fica a mêÂ¡quina.

## Limites

- O que mora no servidor do fabricante nêÂ£o vem (ex.: a biblioteca SmartArt do PowerPoint).
- Chega a ~80%, nêÂ£o êÂ  êÂºltima milha.
- Modelos de fronteira (Claude, Codex, Gemini) êÂ s vezes recusam partes e podem fechar a porta; por isso o modelo local.

## Uso responsêÂ¡vel

"Sem trava" significa o modelo nêÂ£o recusar tarefas **legêÂ­timas** de engenharia reversa; nêÂ£o êÂ© para nada ilegal.

- Use em programa que vocêÂª tem e usa, para interoperabilidade e uso prêÂ³prio.
- Escreva do zero, com nome, êÂ­cone e visual seus. NêÂ£o redistribua cêÂ³digo, êÂ­cones, textos ou marcas do fabricante.
- Vender cêÂ³pia esbarra em direito autoral e licenêÂ§a. NêÂ£o quebre proteêÂ§êÂ£o contra cêÂ³pia, licenêÂ§a ou DRM.
- O REA nêÂ£o êÂ© sandbox: binêÂ¡rio desconhecido sêÂ³ em mêÂ¡quina isolada.

## O que foi medido e o que nêÂ£o foi

| Item | Status |
|---|---|
| dsh local + Ollama (`qwen3.8:27b`) | medido (dsh-sandbox, 08/2026) |
| REA, anêÂ¡lise JS sem Ghidra | medido: 6.3.0 em 20 s (97 arquivos); 6.4.0 em 94,5 s (202 arquivos JS, pico 1,26 GB) |
| REA 6.3.0 travando em JS gigante / `rea-com-timeout.sh` | medido |
| Modelos sem trava da tabela | nêÂ£o medido |
| REA como MCP dentro do dsh | nêÂ£o medido |
| Ghidra nesta mêÂ¡quina (sêÂ³ JDK 8) | nêÂ£o medido |
| Clone do QuickTime, custos e tempos do vêÂ­deo | nêÂ£o medido |

## Veja tambêÂ©m

- Guia anterior, com a têÂ©cnica e os casos: [inematds/rea-engenharia-reversa](https://inematds.github.io/rea-engenharia-reversa/guia/)
- REA: [github.com/morluto/rea](https://github.com/morluto/rea) êÂ· [rea.tools](https://rea.tools/)

## LicenêÂ§a

MIT. ConteêÂºdo aberto e gratuito do **[INEMA.CLUB](https://inema.club)**.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>