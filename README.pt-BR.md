# Luz de retrato · Calculadora de luz · ARA 3541

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula a luz para quadros de retrato: valor de exposição, stops de ISO e pares equivalentes abertura/velocidade.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Calcula a luz para quadros de retrato: valor de exposição, stops de ISO e pares equivalentes abertura/velocidade. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Um stop dobra ou divide a luz; o EV conta esses stops.
- Pares equivalentes mantêm a exposição e mudam o visual: profundidade ou movimento.
- ISO não cria luz; amplifica o que chegou, ruído incluído.
- Filtro ND compra velocidade lenta em luz forte, stop a stop.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:35410> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Abertura (número f)** = `2.8`
- **Velocidade (1/x s, digite x)** = `200.0`
- **ISO** = `200.0`
- **Filtro ND (stops)** = `0.0`

Saídas:

- **Valor de exposição EV (ISO 100)**: `10.61`
- **Stops de ISO acima de 100**: `1.0`
- **Velocidade equivalente em f/8 (1/x)**: `24.5`
- **Abertura equivalente em 1/250 (f)**: `2.5`

```console
$ ./bin/ara3541 demo
Portrait Lighting Light Calculator
{"agent": "ara3541", "name": "Portrait Lighting Light Calculator", "inputs": [2.8, 200.0, 200.0, 0.0], "result": [10.61, 1.0, 24.5, 2.5]}
$ ./bin/ara3541 calculate 2.8 200.0 200.0 0.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3541","port":35410}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não fotômetro: a matemática de exposição é exata para o modelo (EV, stops, pares equivalentes), mas cena real, medição e gosto decidem o quadro. Armazenamento e impressão são estimativas - verifique backups e impressões de teste. Suas fotos nunca saem desta máquina.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
