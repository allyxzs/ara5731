# Organizador de Backup Pessoal · ARA 5731

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5731/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5731/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Backup Pessoal logo">

**Organizador de backup pessoal com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de backup pessoal com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo na sua pasta: nomeie caixas, digitalizações e fichas uma vez e a busca para de comer a primeira meia hora de cada visita.
- Backup nunca testado é esperança, não cópia: três cópias, duas mídias, uma em outro lugar e um ensaio de restauração no calendário.
- Progresso é informação, não pressão: uma semana de arquivo mais lenta é dado para o plano, e o cuidado com originais frágeis vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu arquivo, nomes, datas ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:57310> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (cópias de backup pessoal)** = `28.0`
- **Já organizados** = `7.0`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `7.0`

Saídas:

- **Falta organizar**: `21.0`
- **Necessário por semana**: `3.0`
- **Projeção de organizados**: `21.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5731 demo
Personal Backup Organizer
{"agent": "ara5731", "name": "Personal Backup Organizer", "inputs": [28.0, 7.0, 2.0, 7.0], "result": [21.0, 3.0, 21.0, 25.0]}
$ ./bin/ara5731 calculate 28.0 7.0 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5731","port":57310}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu arquivo, nomes e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Arquivos pessoais e familiares ficam só neste aparelho: nomes, datas, digitalizações e notas nunca são enviados. Compartilhe só o que é seu compartilhar, com consentimento das pessoas vivas citadas. Backup nunca testado é esperança, não cópia: três cópias, duas mídias, uma em outro lugar e um ensaio de restauração no calendário.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (57xx · Memória, Arquivos & Preservação Digital).
