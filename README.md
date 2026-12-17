# Painel do Setor de Calçados — CNAE 15.3 e 15.4

Painel executivo estático (sem framework, sem build step de JS) sobre a
fabricação de calçados e de partes para calçados no Brasil. Construído a partir
do painel têxtil e de confecções, que veio do painel de celulose e papel
(`pedroazevedofiesp/dashboard-copagrem`), do de borracha e do de fundição.

O seletor de segmento é uma caixa de seleção com 7 recortes:

| Recorte | Código no painel | O que soma |
|---|---|---|
| Calçados e partes - Total | `total` | as 5 classes |
| Calçados - Total | `153` | classes 15.31 a 15.39 (grupo 15.3) |
| Calçados de couro | `1531` | todas as subclasses da classe 15.31 |
| Tênis | `1532` | classe 15.32 |
| Calçados sintéticos | `1533` | classe 15.33 |
| Calçados de outros materiais | `1539` | classe 15.39 |
| Partes para calçados | `1540` | classe 15.40 (grupo 15.4) |

Os totais somam os dados de origem das classes (bloco `agregados` do
`config_painel.json`). Cada NCM está em uma só classe, então não há dupla contagem
no comércio exterior.

## Divisão 15: o que é do setor e o que não é

Calçados não são uma divisão CNAE própria. O IBGE só publica alguns dados por
divisão: o índice de produção física (PIM-PF 3.15), o IPP e a PINTEC. Esses números
são da **divisão 15 inteira**, que inclui também curtumes (15.1) e artigos de viagem e
de couro (15.2). O painel avisa isso nos textos. RAIS, CAGED, Comex, BNDES, CEMPRE e a
PIA-Empresa são das classes de calçados. Nos totais, a PIA é a soma das classes: os
agregados têm `"divisao_inteira": false` no `config_painel.json`, para não receberem o
número da divisão com curtumes e artefatos.

## Cesta de produtos (comércio exterior)

Não existe correspondência oficial entre atividade (CNAE) e produto (NCM). A
cesta segue o algoritmo por produto do diagnóstico setorial da FIESP, setor
"Couro e calçados", componentes 1082 a 1090: todo o capítulo 64 da NCM (40
códigos). Os componentes misturam materiais, então cada NCM vai para a classe
pela posição SH, que separa o material da parte superior:

| Classe | NCM |
|---|---|
| 15.31 couro | 6403 e 6405.10 |
| 15.32 tênis | 6404.11 (calçados para esporte de matéria têxtil) |
| 15.33 sintético | 6401 e 6402 (borracha ou plástico) |
| 15.39 outros materiais | 6404.19, 6404.20, 6405.20 e 6405.90 |
| 15.40 partes | 6406 |

A NCM não separa o tênis dos outros calçados de mesmo material: o tênis de couro
fica em 15.31 e o de material sintético em 15.33. Por isso a cesta de 15.32 é
parcial e o painel mostra uma nota nesse recorte. Couro curtido (4104 a 4107,
4112 a 4114) e máquinas para couro e calçados (8453) aparecem como produtos
relacionados, fora do setor. A lista completa está em `cesta_componentes.csv`
e as regras em `../Setor Calcados/2_Scripts/config_setor.R`. **A distribuição por
classe precisa ser validada com quem conhece o setor.**

## Aba Cadeia Produtiva

Diagrama de onde vêm os insumos e para quem vão os calçados, com as Contas
Nacionais do IBGE (TRU nível 68, 2010–2021, e MIP 2015). Configurada em
`cadeia_config.json`: produto 15001 (calçados e artefatos de couro) e atividade
1500. Nas Contas Nacionais o IBGE junta calçados, couro curtido e artefatos de
couro num produto só. Em 2021, 73% do produto foi direto para o consumo das
famílias, 14% para exportação e 12% para a própria atividade (couro, cabedais e
solados que viram calçado). Ver `COMO_REPLICAR_CADEIA.md`.

## Estrutura

```
config_painel.json      Tudo o que é específico do setor (divisão, CNAEs, totais, rótulos, prefixos de arquivo, notas)
cadeia_config.json      Aba Cadeia Produtiva e pesos do cenário de demanda do simulador
cesta_componentes.csv   NCM e PRODLIST de cada produto (componente do algoritmo da FIESP) e a classe CNAE dele
3_Dados_Tratados_CSV/   CSVs tratados, separador ';' e decimal ','
build_data.py           Lê os CSVs e gera data/data.json, data/setores/*.json e data/energia/*.json
build_downloads.py      Lê os CSVs e gera data/downloads/*.xlsx (botão "Baixar dados" de cada seção)
extrair_cadeia.py       Gera os CSVs Cadeia_* a partir das tabelas do IBGE (TRU/MIP)
index.html, css/, js/   O site (js/charts.js: gráficos SVG; js/main.js: filtros, cálculos e gráficos)
tests/test_build_data.py Testes de fumaça do pipeline (pytest)
ATUALIZACAO.md          Como atualizar os dados, fonte por fonte
```

A coleta fica ao lado, em `../Setor Calcados/` (fora do git): `2_Scripts/` com os
scripts em R e Python e `config_setor.R`, o único arquivo que muda de um setor
para outro. Os caches de microdados grandes (Comex Stat bruto, TRU, PIA-Produto,
PINTEC) são compartilhados com a pasta do painel de celulose e papel por junção
de diretório; a RAIS e o CAGED baixam numa pasta própria.

## Como regenerar os dados

Pré-requisito: Python 3.10+.

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python build_data.py
.venv\Scripts\python build_downloads.py
```

## Como rodar localmente

```powershell
.venv\Scripts\python -m http.server 8797
```

Abre em `http://localhost:8797`.

## Testes

```powershell
.venv\Scripts\python -m pytest
```

## Fontes de dados

| Bloco | Base | Cobertura |
|---|---|---|
| Produção física | IBGE — PIM-PF, divisão 3.15 (índice) | mensal, desde 2002 |
| Financeiro | IBGE — PIA-Empresa por classe (2007–2024) | anual |
| Emprego formal | RAIS (microdados públicos do PDET, FTP) | 2006 em diante (anual) |
| CAGED | CAGED + Novo CAGED (microdados públicos do PDET, FTP) | jan/2008 em diante (mensal) |
| Comércio exterior | MDIC — Comex Stat, por cesta de NCM | 2006 em diante (anual, ano corrente parcial) |
| Comércio exterior (contexto mundial) | UN Comtrade (proxy por HS) | 2015–2024 (anual) |
| Mercado doméstico | IBGE — PIA-Produto + Comex Stat | 2007–2024 (anual) |
| Inovação | IBGE — PINTEC Semestral (divisão 15) | 2021 em diante |
| Energia Industrial | EPE (consumo) + MME/ANEEL (tarifa média faturada) | 2012 em diante (mensal) |
| BNDES | Desembolsos por UF/porte/instrumento | anual |
| Cadeia Produtiva | IBGE — TRU nível 68 + MIP 2015 | 2010–2021 (anual) |

## Publicação (GitHub Pages)

`.github/workflows/build.yml` roda os testes, regenera `data/` e publica o site
a cada push na branch `main`. Ainda não há repositório no GitHub para este painel.
