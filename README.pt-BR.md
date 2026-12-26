# Cronista de Coleção de Jogos · ARA 4557

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4557/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4557/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Coleção de Jogos logo">

**Cronista de coleção de jogos com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de coleção de jogos com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva a história enquanto está quente: quem jogou, o ponto de virada e a frase que todos repetirão por anos.
- Coleção é cardápio, não parede de troféus: se um jogo não foi à mesa em um ano, empreste para quem vai jogar.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45570> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Memórias a registrar (auditorias de prateleira)** = `26.0`
- **Já registradas** = `6.5`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `7.0`

Saídas:

- **Falta registrar**: `19.5`
- **Necessário por semana**: `2.79`
- **Projeção de registradas**: `26.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4557 demo
Game Collection Chronicler
{"agent": "ara4557", "name": "Game Collection Chronicler", "inputs": [26.0, 6.5, 3.0, 7.0], "result": [19.5, 2.79, 26.0, 25.0]}
$ ./bin/ara4557 calculate 26.0 6.5 3.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4557","port":45570}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Coleção é cardápio, não parede de troféus: se um jogo não foi à mesa em um ano, empreste para quem vai jogar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
