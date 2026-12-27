# Curador de Segurança na Água · ARA 5664

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5664/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5664/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Segurança na Água logo">

**Curador de segurança na água com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de segurança na água com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela casa que você realmente tem: seus cômodos, rotinas e notas neste aparelho vencem qualquer lista genérica, e detalhes de saúde ficam privados.
- Segurança na água começa antes de alguém se molhar: um vigia nomeado, barreiras que fecham sozinhas e aula de natação tratada como habilidade de vida, não extra.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56640> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (lições de segurança na água)** = `34.0`
- **Já classificados** = `8.5`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `8.0`

Saídas:

- **Falta classificar**: `25.5`
- **Necessário por semana**: `3.19`
- **Projeção de classificados**: `24.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5664 demo
Water Safety Curator
{"agent": "ara5664", "name": "Water Safety Curator", "inputs": [34.0, 8.5, 2.0, 8.0], "result": [25.5, 3.19, 24.5, 25.0]}
$ ./bin/ara5664 calculate 34.0 8.5 2.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5664","port":56640}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança na água começa antes de alguém se molhar: um vigia nomeado, barreiras que fecham sozinhas e aula de natação tratada como habilidade de vida, não extra.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
