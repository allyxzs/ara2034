<p align="center"><img src="assets/demo.gif" alt="ARA 2034 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 2034 logo" width="140"></p>

# ARA 2034 — Planejador de Flexibilidade da Rede Inteligente

**Planeja resposta à demanda e flexibilidade da rede: carga dos alimentadores versus capacidade firme, folga para cortar o pico e quais blocos de flexibilidade acionar primeiro.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara2034/actions/workflows/ci.yml/badge.svg)

## O que faz

Planeja resposta à demanda e flexibilidade da rede: carga dos alimentadores versus capacidade firme, folga para cortar o pico e quais blocos de flexibilidade acionar primeiro.

Cada item traz `demand`, `capacity` e `urgency` (1–5). O planejador calcula utilização, folga, pontuação de prioridade (urgência × utilização), estado OK/atenção/crítico, totais e uma recomendação (ampliar, rebalancear ou monitorar).

- Unique dark premium dashboard: grid load curve shave, accent `#818cf8`
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interface

![ARA 2034](assets/print.png)

## Gráfico gerado pelo próprio código

![chart](assets/grafico.svg)

## Rodar localmente

Python, standard library only.

```bash
./bin/ara2034 demo
./bin/ara2034 plan exemplo/items.json
./bin/ara2034 grafico assets/grafico.svg
./bin/ara2034 serve   # http://127.0.0.1:20340
make check
```

## Demo determinística

```text
$ ./bin/ara2034 demo
ARA 2034 — Smart Grid Flexibility Planner (demo, 2026-12-18)
... utilization, headroom, priority score and status per item (MW) ...
```

## Exemplo de entrada

Dados fictícios e fixos em [`exemplo/items.json`](exemplo/items.json), totalmente offline.

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara2034","porta":20340}` |
| GET | `/api/demo` | deterministic demo summary |
| POST | `/api/plan` | plan from JSON body `{"items":[...]}` |

## Testes

```bash
make check
```

Cobre a matemática do núcleo, validação, os três dicionários da UI (mesmas chaves), links dos READMEs e a API local.

## Privacidade

Local primeiro: escuta só em `127.0.0.1`, sem rede externa, sem CDN, sem telemetria, só biblioteca padrão, zero dependências.

## Limites honestos

Apenas apoio ao planejamento, baseado só nos números que você fornece. Não lê sensores, não controla equipamentos e não substitui orientação profissional, de segurança, ambiental ou oficial. Dados da demo são fictícios e fixos (2026-12-18).

## Licença

MIT © 2026 allyxzs
