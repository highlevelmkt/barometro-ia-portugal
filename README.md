# Barómetro HLM: quem as IAs recomendam na sua cidade

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25138096.svg)](https://doi.org/10.5281/zenodo.25138096)

Dados abertos de um estudo da High Level Marketing (HLM). Quando alguém pede a uma IA uma empresa local, que empresas lhe aparecem? E de onde vem cada nome? Medimos isso no ChatGPT, no Perplexity, no Resumo de IA do Google e, desde o n.º 2, no Copilot (pesquisa do Bing), em cidades portuguesas.

- **Relatório da edição n.º 2 (fonte principal):** https://www.highlevelmkt.com/relatorios/barometro-ia-quem-as-ias-recomendam-2026-11
- **Relatório da edição n.º 1:** https://www.highlevelmkt.com/relatorios/barometro-ia-quem-as-ias-recomendam-2026-10
- **DOI (Zenodo):** [10.5281/zenodo.25138096](https://doi.org/10.5281/zenodo.25138096) (edição n.º 2, v2.1.1, 18 capitais) · [10.5281/zenodo.25136434](https://doi.org/10.5281/zenodo.25136434) (v2.0.1, 13 capitais) · [10.5281/zenodo.23801213](https://doi.org/10.5281/zenodo.23801213) (edição n.º 1). Todas as versões: [10.5281/zenodo.23801212](https://doi.org/10.5281/zenodo.23801212).
- **Licença dos dados:** CC BY 4.0 (ver `LICENSE`). Pode usar, adaptar e republicar, desde que cite a fonte.
- **Nomes de empresas:** não são publicados. Cada empresa tem um código anónimo.

## Edição n.º 1: o essencial

Recolha a 29/10/2026, das 17:29 às 17:43 (hora de Lisboa). Foram 30 perguntas, todas com resposta.

- **As IAs quase não concordam.** As 30 respostas deram 94 recomendações. Só 8 empresas (9 %) foram recomendadas por dois motores para a mesma pergunta e cidade. Nenhuma foi recomendada pelos três.
- **Cada motor procura num sítio diferente.**
  - **Google:** 18 das 37 recomendações (49 %) vieram de uma página do site da empresa sobre aquele serviço naquela cidade.
  - **ChatGPT:** 33 das 35 (94 %) vieram com nota, morada e telefone de fichas de mapa.
  - **Perplexity:** 13 das 22 (59 %) vieram de diretórios de orçamentos.
- **A página local conta.** Em 61 recomendações a fonte era uma página web. Em 40 delas (66 %) era uma página sobre aquele serviço naquela cidade.
- **O Resumo de IA já é a regra.** Apareceu nas 10 pesquisas feitas no Google. Só 4 das 34 recomendações do Resumo (12 %) estavam no top 3 do mapa local da mesma pesquisa.

## Edição n.º 2: o essencial

Recolha de 24 a 28/11/2026 às 17:30 (Google, ChatGPT e Copilot, sem sessão), a 02/12/2026 (Perplexity, com sessão; ver «Limites»), a 04/12/2026 (ChatGPT no Norte), a 10/12/2026 (Google no Norte), a 11/12/2026 (Google em Aveiro, Coimbra, Leiria e Viseu, repetindo 18 pesquisas sem resposta a 24/11) e a 12/12/2026 (Perplexity no Norte, com sessão; desde a v2.1). Cobre **6 ofícios** nas **18 capitais de distrito**, com o ChatGPT, o Google e o Perplexity (o Copilot só em 2 ofícios): remodelações, eletricista, canalizador, pintura, telhados e limpezas. Há também variantes por língua (inglês, português do Brasil) e por intenção («barato», «urgente», «o melhor»).

- **Respostas:** 440 de 441 corridas previstas (99,8 %), com 1739 recomendações.
  - Desde a v2.1, o Norte tem também o Perplexity (30 perguntas a 12/12, com sessão).
  - Há 1 pesquisa do Google sem resposta («Tente mais tarde», Faro).
- **As IAs concordam um pouco mais, mas pouco.** Nas 18 capitais, com os três motores, 238 de 1049 empresas (23 %, pouco mais de 1 em 5) aparecem em mais de um motor na mesma pergunta, e 40 (3,8 %, cerca de 1 em 26) nos três. Nas 13 capitais da v2.0.1 eram 21 % e 3,9 % («1 em 25»); o Norte sozinho dá 25 % e 3,6 %. No n.º 1 era cerca de 1 em 10, e nenhuma nos três. No Alentejo a concordância chega a cerca de 3 em 10.
- **O ChatGPT quase não muda.** Nas perguntas repetidas do n.º 1 (5 cidades), cerca de 8 em 10 empresas que recomendou agora já as tinha recomendado no fim de Outubro.
- **O ChatGPT já recomenda empresas com nota baixa nas cidades pequenas.** Cerca de 1 em 4 recomendações tem nota abaixo de 4,5. Nas cidades do n.º 1 é cerca de 1 em 25. No Norte é cerca de 1 em 5, e no Porto nenhuma.
- **O Resumo de IA do Google já é a regra nas 18 capitais.** Apareceu em 132 das 134 pesquisas que responderam (99 %; 98 % de todas as tentativas). No Norte, com as três IAs, cerca de 1 em 4 empresas (77 de 304) aparece em mais de uma.
- **O Perplexity sem conta deixou de responder.** Falhou as 165 perguntas feitas sem sessão, entre 24/11 e 10/12. Com conta, quase metade das fontes que consulta são diretórios (entre 43 % e 52 %, conforme se contem ou não os diretórios gerais de empresas; 13 capitais, 02/12). No Norte, a 12/12, passou a usar cartões de lugares com dados do Google Maps em 26 das 30 respostas, o que não fez a 02/12.
- **O Copilot vive de fichas do Bing e de diretórios** (58 % e 41 %). Citou o site de uma empresa só 1 vez em 108.
- **«Urgente» muda as respostas.** No ChatGPT, a pergunta com «urgente» leva-o a citar o site da própria empresa em cerca de 6 em 10 recomendações. Na pergunta normal quase nunca o faz.

Os ficheiros do n.º 2 são **agregados**, por motor, região, ofício e pergunta. Não há uma linha por empresa.

## Método (n.º 1)

| | |
|---|---|
| Perguntas | «Quem faz remodelações de casas em [cidade]? Recomende 3 empresas.» e «Preciso de um eletricista em [cidade]. Que empresas recomenda?» No Porto: «no Porto». |
| Cidades | Lisboa, Setúbal, Leiria, Porto e Aveiro |
| Motores | Google com o Resumo de IA (`google.pt`, `hl=pt-PT`), ChatGPT (sem sessão, pesquisa web activa) e Perplexity (sem sessão) |
| Local | Um browser, sem sessão iniciada, a partir de um IP em São Domingos de Rana (Grande Lisboa) |
| Registo | Para cada empresa recomendada: posição, tipo de fonte, se a página é sobre aquele serviço naquela cidade, e a nota no Google, se a IA a mostrou. No Google, também o top 3 do mapa local. |

O esquema de cada ficheiro está em [`dados/LEIA-ME.md`](dados/LEIA-ME.md).

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `dados/edicao-01/barometro-01-2026-10-29.csv` | Uma linha por empresa recomendada (94) e por lugar no top 3 do mapa do Google (27). |
| `dados/edicao-01/barometro-01-2026-10-29-resumo-cidades.json` | Totais por cidade, ofício e motor. |
| `dados/edicao-02/n2_cobertura.csv` | Corridas previstas, feitas, sem resposta e bloqueadas, por bloco e motor. |
| `dados/edicao-02/n2_fontes_motor_regiao_oficio.csv` | Recomendações por tipo de fonte, por motor, região, ofício e variante. |
| `dados/edicao-02/n2_sobreposicao_por_pergunta.csv` | Empresas distintas e empresas recomendadas por 2 ou 3 motores, por cidade e ofício. |
| `dados/edicao-02/n2_comparacao_n1.csv` | Nas cidades do n.º 1: quantas empresas de Novembro já tinham sido recomendadas em 29–31/10. |
| `dados/edicao-02/n2_variantes.csv` | Língua e intenção: empresas em comum com a pergunta base e tipo de fonte. |

## Limites

- **É uma fotografia de um dia, não um censo.** Uma pergunta por motor, à mesma hora, sem sessão e a partir de um só ponto. As respostas das IAs mudam de pessoa para pessoa e de dia para dia.
- **A amostra é pequena.** Com 94 recomendações, diferenças de poucos pontos não têm significado.
- **Cobre pouco.** Só 2 ofícios e 5 cidades.
- **Fontes por indicar.** Em 16 recomendações o ChatGPT não indicou de onde vinha a nota.
- **86 ou 85 empresas.** O relatório fala em 86 empresas: é a soma das empresas distintas em cada cidade e ofício. O CSV tem 85 códigos, porque uma empresa de Aveiro foi recomendada nos dois ofícios e tem o mesmo código nos dois.
- **Um cliente da HLM.** Uma das 94 recomendações é de um cliente da HLM, e isso não teve qualquer efeito na recolha.

### Limites do n.º 2

- **O Norte foi recolhido mais tarde, e faltam o Gemini e o Meta AI.**
  - As 5 capitais do Norte (Braga, Bragança, Porto, Viana do Castelo e Vila Real) têm ChatGPT (04/12, às 13:00), Google (10/12, às 13:00), Copilot e, desde a v2.1, Perplexity (12/12, sábado, entre as 22:26 e as 22:35, com sessão). Até à v2.0.1 o Norte entrava na sobreposição só com 2 motores.
  - Em 9 das 30 respostas do Norte o Perplexity refere que é sábado e puxa serviços de urgência. As outras recolhas foram em dias úteis.
  - O Gemini e o Meta AI não chegaram a correr.
- **O Perplexity correu com sessão.**
  - Sem sessão, deixou de responder a partir de 24/11. As 105 perguntas foram refeitas a 02/12, com uma conta gratuita, e as 30 do Norte a 12/12, com a mesma conta.
  - No n.º 1 correu sem sessão. Por isso, a comparação directa do Perplexity entre edições tem esta ressalva.
- **O Google deu «Tente mais tarde» em 19 pesquisas**: 18 a 24/11 e 1 a 26/11. As 18 de 24/11 (Aveiro, Coimbra, Leiria e Viseu) foram repetidas a 11/12, entre as 13:00 e as 13:14, e todas responderam. Nessas 18, o tipo de fonte de cada empresa foi inferido. Falta Faro (telhados), que conta como sem resposta e não como «sem IA nesta cidade».
- **Contagens revistas à mão.** A sobreposição entre motores usa o nome normalizado das empresas e, desde a v2.0.1, uma revisão manual de 21 perguntas onde a regra automática juntava nomes genéricos diferentes (por exemplo, vários «canalizador 24 horas») ou separava a mesma empresa. A comparação com o n.º 1 usa o nome normalizado e foi conferida à mão no ChatGPT (32 de 39).
- **Datas diferentes.**
  - O Perplexity é de 02/12, entre 6 e 8 dias depois dos outros motores; no Norte é de 12/12.
  - O ChatGPT do Norte é de 04/12 e o Google do Norte de 10/12, entre 7 e 17 dias depois dos outros blocos, e à tarde (13:00) e não às 17:30.
  - A base em português de Portugal das variantes é de outro dia.
- **Clientes da HLM.** Há clientes da HLM entre as empresas recomendadas, sobretudo em Setúbal, e isso não teve qualquer efeito na recolha.

## Edições

| Edição | Recolha | Estado |
|---|---|---|
| n.º 1 | 29/10/2026 | publicada (`v1.0.0`) |
| n.º 2 | 24/11–12/12/2026 | publicada (`v2.0.0`); corrigida (`v2.0.1`, 12/12/2026); Norte completo (`v2.1.0`; `v2.1.1` só corrige a ficha do Zenodo, DOI 10.5281/zenodo.25138096) |

Cada edição sai numa release com o número da versão. As correcções ficam descritas na release e nunca apagam a versão anterior.

### Verificação independente (12/12/2026)

A contagem de empresas iguais entre IAs foi feita por dois avaliadores às cegas (acordo de 99,9 % em 4 099 pares de nomes, kappa de Cohen 0,99), com um terceiro a desempatar os 2 casos de desacordo; as contas foram refeitas por um revisor independente a partir dos ficheiros deste repositório. Os 751 incluem uma pergunta (Faro, telhados) em que o Google não respondeu, marcada com `motores = 2` no CSV; sem ela, 745 empresas, 21,6 % em mais de uma IA e 3,9 % nas três. As conclusões não mudam.

No Norte (v2.1) repetiu-se o mesmo processo: dois avaliadores às cegas (acordo de 99,9 % em 1 767 pares de nomes, kappa de Cohen 0,995), com um terceiro a desempatar o único caso de desacordo.

## Versão 2.1 (12/12/2026): o Norte com as três IAs

O Perplexity do Norte (30 perguntas) foi recolhido a 12/12. Mudam só as linhas do Norte: `n2_cobertura.csv` (Perplexity 30 de 30), `n2_fontes_motor_regiao_oficio.csv` (+6 linhas, 163 recomendações), `n2_sobreposicao_por_pergunta.csv` (as 30 perguntas do Norte passam a `motores = 3`) e `n2_comparacao_n1.csv` (+2 linhas do Porto).

| | v2.0.1 (13 capitais) | v2.1 (18 capitais) |
|---|---|---|
| Empresas diferentes (perguntas com os 3 motores) | 745 | 1049 |
| Em 2 ou mais motores | 161 (21,6 %) | 238 (22,7 %) |
| Nos 3 motores | 29 (3,9 %, «1 em 25») | 40 (3,8 %, cerca de 1 em 26) |

## Pré-registo da edição n.º 3 (29/12/2026)

O método da edição n.º 3 está registado em [`preregisto/barometro-n3.md`](preregisto/barometro-n3.md), antes da recolha marcada para 12 a 16 de Janeiro de 2027. DOI do pré-registo: [10.5281/zenodo.25753213](https://doi.org/10.5281/zenodo.25753213). Os programas e os ficheiros internos estão selados em [`preregisto/selos-n3.sha256`](preregisto/selos-n3.sha256). Os dados da edição n.º 2 não mudaram: para os citar, continue a usar o DOI da v2.1.1.

## Pré-registo do estudo dos factores (12/12/2026)

Antes de recolher os dados confirmatórios, registámos as hipóteses e o plano de análise em [`preregisto/factores-n2.md`](preregisto/factores-n2.md): o que distingue as empresas que as IAs recomendam das que ficam de fora na mesma lista do Google Maps. Os ficheiros internos com nomes de empresas (não publicados) estão selados em [`preregisto/selos.sha256`](preregisto/selos.sha256): qualquer alteração posterior muda a impressão digital.

## Correcção v2.0.1 (12/12/2026)

Antes do envio à imprensa, revimos à mão todas as empresas que a regra automática dava como «a mesma» em motores diferentes (160 grupos nas 13 capitais com 3 motores e 27 no Norte), e procurámos também a mesma empresa com nomes diferentes. Só muda `n2_sobreposicao_por_pergunta.csv` (20 de 108 linhas):

| | v2.0.0 | v2.0.1 |
|---|---|---|
| Empresas diferentes (13 capitais, 3 motores) | 733 | 751 |
| Em 2 ou mais motores | 160 (22 %) | 161 (21 %) |
| Nos 3 motores | 33 (4,5 %, «1 em 20») | **29 (3,9 %, «1 em 25»)** |
| Norte, Google e ChatGPT | 27 de 188 (14 %) | 24 de 204 (12 %) |

As outras contas foram refeitas com um script independente e confirmam a v2.0.0: Resumo de IA em 132 de 135 pesquisas, ChatGPT 32 de 39 empresas repetidas do n.º 1, notas abaixo de 4,5 em 43 de 158 nas cidades pequenas, «urgente» com site próprio em 13 de 21 e 960 fontes do Perplexity.

## Como citar

> High Level Marketing (2026). *Barómetro HLM: quem as IAs recomendam na sua cidade, n.º 1* [Conjunto de dados]. Recolha de 29/10/2026. Zenodo. https://doi.org/10.5281/zenodo.23801213

Edição n.º 2:

> High Level Marketing (2026). *Barómetro HLM: quem as IAs recomendam na sua cidade, n.º 2* [Conjunto de dados]. Recolha de 24/11 a 12/12/2026. Zenodo. https://doi.org/10.5281/zenodo.25138096

Também em `CITATION.cff` (botão «Cite this repository» do GitHub).

## Contacto

Jornalistas e investigadores: https://www.highlevelmkt.com/imprensa · geral@highlevelmkt.com. Encontrou um erro? Abra uma *issue* ou escreva-nos.

---

## English summary

Open data from the HLM Barometer, a study of which local businesses ChatGPT, Perplexity and Google's AI Overviews recommend in Portuguese cities. Edition 1 covers electricians and home renovation in Lisbon, Setúbal, Leiria, Porto and Aveiro: 30 logged-out queries on 29 Oct 2026, with 94 recommendations. Only 8 recommended businesses (9%) were named by two engines for the same query, and none by all three. Each engine relied on a different source: service-and-city pages for Google, map listings for ChatGPT and quote directories for Perplexity. Business names are replaced by anonymous IDs. Licence: CC BY 4.0. DOI: 10.5281/zenodo.23801213. Full report (Portuguese): https://www.highlevelmkt.com/relatorios/barometro-ia-quem-as-ias-recomendam-2026-10

Edition 2 (v2.1.1) covers 6 trades (renovation, electrician, plumber, painting, roofing, cleaning) in all 18 district capitals with Google AI Overviews, ChatGPT and Perplexity (plus Copilot for 2 trades), collected 24 Nov to 12 Dec 2026 (the North's Perplexity queries on 12 Dec). It has 440 answers and 1,739 recommendations. Across the 18 capitals, 238 of 1,049 businesses (23%) were named by more than one engine, and 40 (3.8%, about 1 in 26) by all three (blind double-coded matching, kappa 0.99). ChatGPT barely changed in a month. Perplexity stopped answering logged-out users and was run with a free account. Edition 2 files are aggregates only.
