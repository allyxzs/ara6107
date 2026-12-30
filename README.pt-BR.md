# 🏖️ ARA 6107 · Cronista · Praia e Verão

[![CI](https://github.com/allyxzs/ara6107/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6107/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6107/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6107/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6107/)

## Sobre
Agent local-first e trilíngue de lazer para **Praia e Verão** no papel de **Cronista**. **Função:** Dias de mar, conchas e pôr do sol. Registre momentos, fotos descritas em palavras e retrospectivas.

- 🏖️ Dias de mar, conchas e pôr do sol
- 🏖️ Praia e Verão: escreva o momento enquanto está fresco
- 🏖️ Separe água, protetor solar, sombra e um kit básico de primeiros socorros
- 🏖️ Registre o que funcionou e revise o dia depois

## Print
![ARA 6107 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6107 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6107.cr` with specs in `spec/ara6107_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
