# Dados: esquema

Uma pasta por edição. Os ficheiros de uma edição publicada não mudam. Se houver correcção, sai um ficheiro novo e a release explica o que mudou.

```
dados/
  edicao-01/
    barometro-01-2026-10-29.csv
    barometro-01-2026-10-29-resumo-cidades.json
  edicao-02/
    n2_cobertura.csv
    n2_fontes_motor_regiao_oficio.csv
    n2_sobreposicao_por_pergunta.csv
    n2_comparacao_n1.csv
    n2_variantes.csv
```

Formato: CSV em UTF-8, separado por vírgulas, com cabeçalho. Decimais com ponto (`4.9`). Datas em `AAAA-MM-DD`. Hora de Lisboa.

## `barometro-01-2026-10-29.csv`

Há dois tipos de linha:
- `recomendacao`: uma empresa recomendada numa resposta (94 linhas);
- `mapa_top3`: um dos 3 primeiros lugares do mapa local do Google, na mesma pesquisa (27 linhas). Serve de comparação.

| Coluna | Tipo | Valores | O que é |
|---|---|---|---|
| `edicao` | inteiro | `1` | N.º da edição do barómetro. |
| `data` | data | `2026-10-29` | Dia da recolha. |
| `motor` | texto | `google_resumo_ia`, `chatgpt`, `perplexity` | Motor que respondeu. |
| `cidade` | texto | Lisboa, Setúbal, Leiria, Porto, Aveiro | Cidade da pergunta. |
| `oficio` | texto | `remodelações`, `eletricista` | Serviço pedido. |
| `pergunta` | texto | | Pergunta exacta, tal como foi escrita. |
| `resumo_ia_presente` | 1/0/vazio | | Se o Google mostrou o Resumo de IA. Fica vazio nos outros motores. |
| `mapa_presente` | 1/0/vazio | | Se o Google mostrou o mapa local. Fica vazio nos outros motores. |
| `plataformas_recomendadas` | texto | separadas por `\|` | Plataformas de orçamentos que a resposta mandou consultar (ex.: `Zaask\|Fixando`). |
| `corrida` | inteiro | 1–30 | N.º da pergunta na ordem da recolha. |
| `tipo` | texto | `recomendacao`, `mapa_top3` | Tipo de linha (ver acima). |
| `posicao` | inteiro | 1, 2, 3… | Ordem da empresa na resposta ou no mapa. |
| `empresa_id` | texto | `E001`… | Código anónimo da empresa. A mesma empresa tem o mesmo código em todas as linhas da edição. |
| `fonte_tipo` | texto | ver abaixo | De onde veio a recomendação. Vazio nas linhas `mapa_top3`. |
| `pagina_servico_cidade` | 1/0/`nd`/vazio | | A página citada fala daquele serviço naquela cidade (1) ou não (0). `nd` quando a fonte não é uma página web (ex.: ficha de mapa) ou não foi possível identificar a página. Vazio nas linhas `mapa_top3`. |
| `fonte_inferida` | 1/0/vazio | | 1 quando o ChatGPT não indicou a fonte, mas a nota, o n.º de avaliações e a morada eram iguais aos do mapa do Google na mesma pergunta. |
| `nota` | decimal | 1.0–5.0 ou vazio | Nota da empresa, quando a IA ou o mapa a mostraram. |
| `avaliacoes_banda` | texto | `1-9`, `10-49`, `50-199`, `200+`, vazio | N.º de avaliações em bandas. O número exacto não é publicado. |
| `nota_origem` | texto | ver abaixo | De onde veio a nota. |

### `fonte_tipo`

| Valor | Significado |
|---|---|
| `pagina_servico_cidade` | Página do site da empresa sobre aquele serviço naquela cidade. |
| `site_proprio` | Outra página do site da empresa. |
| `ficha_google` | Perfil da Empresa no Google. |
| `dados_mapa_sem_fonte` | Cartão com nota e morada, sem fonte indicada. |
| `diretorio` | Plataforma de orçamentos (Zaask, Fixando, Habitissimo, CustoJusto). |
| `listicle` | Artigo do tipo «as melhores empresas». |

### `nota_origem`

`google_maps_top3`, `google`, `google_citada_no_resumo`, `google_inferida_igual_mapa`, `chatgpt_sem_fonte`, `chatgpt_igual_mapa_google`, `habitissimo`, `zaask`. Vazio quando não houve nota.

## `barometro-01-2026-10-29-resumo-cidades.json`

Totais por cidade → ofício → motor:
- `n`: n.º de recomendações;
- `fontes`: contagem por `fonte_tipo`;
- `ai_overview`: se o Google mostrou o Resumo de IA;
- `plataformas`: n.º de plataformas que a resposta mandou consultar.

Por cidade e ofício há também:
- `empresas_distintas`: empresas diferentes;
- `em_2_motores`: empresas recomendadas por dois motores.

## Contagens que convém saber

- **Empresas distintas:** o relatório diz 86, que é a soma por cidade e ofício. O CSV tem 85 códigos `empresa_id` nas linhas `recomendacao`, porque uma empresa de Aveiro foi recomendada nos dois ofícios.
- **Recomendações:** 94 = Google 37 + ChatGPT 35 + Perplexity 22.

## O que não está nos dados, de propósito

- **Nomes de empresas, domínios, URLs das fontes, moradas e telefones.** Muitas empresas são empresários em nome individual, e o nome é um dado pessoal.
- **O texto das respostas das IAs.** Só se publica a classificação de cada resposta.
- **A anatomia de cada empresa** (site, dados estruturados, WhatsApp). Pode sair mais tarde, só em totais por grupo.

## Ficheiros previstos (não publicados ainda)

- **`edicao-01/estabilidade-2026-10-30-31.csv`:** repetição das 30 perguntas a 30 e 31/10, com o mesmo esquema. Mede se cada IA repete as empresas de um dia para o outro. Só sai depois de estar no relatório do site.

## Edição n.º 2 (`edicao-02/`): ficheiros agregados

O n.º 2 só publica **contagens**. Não há linhas por empresa nem códigos de empresa. Regiões: Norte, Centro, Lisboa e Vale do Tejo, Alentejo e Algarve. Santarém conta em Lisboa e Vale do Tejo.

Motores: `Google` (Resumo de IA), `ChatGPT`, `Perplexity` (com sessão, ver o README) e `Copilot` (pesquisa do Bing; só eletricista e remodelações, nas 18 capitais).

Variantes:
- `base`: pergunta em PT-PT;
- `quem_pergunta`: em inglês (`en`) ou português do Brasil (`pt-BR`);
- `intencao`: «barato», «urgente» ou «o melhor».

### `n2_cobertura.csv`

| Coluna | O que é |
|---|---|
| `bloco` | Bloco de recolha: `centro-litoral`, `centro-interior-lvt`, `sul`, `variantes` ou `norte`. |
| `motor` | Motor. |
| `previstas` | Corridas previstas. |
| `feitas` | Corridas com resposta lida. |
| `feitas_sem_resumo_ia` | No Google, pesquisas feitas em que não apareceu Resumo de IA (sem mensagem de erro). |
| `nao_respondeu` | No Google, pesquisas com «Não é possível gerar um resumo de IA neste momento». Contam como falha, não como ausência de IA. |
| `bloqueadas` | Corridas que não se fizeram. |

### `n2_fontes_motor_regiao_oficio.csv`

Uma linha por motor × região × ofício × variante.
- `corridas`: respostas feitas;
- `empresas`: recomendações;
- as outras colunas contam as recomendações por `fonte_tipo` (ver acima).
- Atenção: nas linhas Google · Centro (Aveiro, Coimbra, Leiria e Viseu), 18 das 24 respostas são da repetição de 11/12. Nessas o `fonte_tipo` foi inferido: diretório nas listas «Outras opções», site próprio quando o site aparece nas fontes, e ficha Google nos outros casos.

Valores novos em relação ao n.º 1:
- `ficha_bing`: ficha do Bing Places, só no Copilot;
- `rede_social`: página de Facebook como única fonte.

### `n2_sobreposicao_por_pergunta.csv`

Perguntas base com Google, ChatGPT e Perplexity. O Copilot fica de fora. Desde a v2.1 as 5 cidades do Norte entram com os 3 motores (Google 10/12, ChatGPT 04/12, Perplexity 12/12). A única linha com `motores = 2` é Faro, telhados (o Google não respondeu).

| Coluna | O que é |
|---|---|
| `motores` | Quantos motores responderam a essa pergunta (2 ou 3). |
| `empresas_distintas` | Empresas diferentes nas respostas. |
| `em_2_motores_ou_mais` | Empresas recomendadas por 2 ou 3 motores. |
| `nos_3_motores` | Empresas recomendadas pelos 3. |

A igualdade entre empresas usa o nome normalizado, sem acentos nem palavras genéricas como o ofício ou a cidade, revisto à mão e verificado por dupla codificação às cegas (ver o README).

### `n2_comparacao_n1.csv`

Cidades e ofícios do n.º 1 com dados no n.º 2: Aveiro, Leiria, Lisboa, Setúbal e Porto × remodelações e eletricista. O Porto tem ChatGPT (04/12), Google (10/12) e, desde a v2.1, Perplexity (12/12).

| Coluna | O que é |
|---|---|
| `empresas_n2` | Recomendações do motor no n.º 2. |
| `ja_dadas_pelo_mesmo_motor_29_10` | Quantas o mesmo motor já tinha dado a 29/10. |
| `ja_dadas_pelo_mesmo_motor_29_31_10` | Quantas o mesmo motor já tinha dado em 29, 30 ou 31/10. As repetições de 30 e 31/10 não estão publicadas como linhas. |
| `ja_dadas_por_qualquer_motor_29_31_10` | Quantas já tinham sido dadas por qualquer motor em 29–31/10. |
| `primeira_igual_29_10` | 1 se a empresa em 1.º lugar é a mesma que a 29/10. |

### `n2_variantes.csv`

Uma linha por motor × cidade × variante.

| Coluna | O que é |
|---|---|
| `tipo` | `lingua` ou `intencao`. |
| `valor` | `en`, `pt-BR`, `barato`, `urgente` ou `o melhor`. |
| `empresas` | Recomendações na variante. |
| `em_comum_com_base_pt_pt` | Quantas também aparecem na pergunta base em PT-PT, no mesmo motor e na mesma cidade. Fica vazio quando não há base: o Porto e todo o Google de Aveiro e Leiria. |
| `empresas_base_pt_pt` | Recomendações na pergunta base. |
| `fonte_site_ou_pagina` | Só na intenção: quantas têm como fonte o site da própria empresa. |
| `fonte_diretorio` | Só na intenção: quantas vêm de diretórios. |

Cada linha assenta numa só resposta. Somar antes de tirar conclusões.
