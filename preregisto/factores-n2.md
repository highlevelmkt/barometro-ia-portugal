# Pré-registo: estudo dos factores do Barómetro HLM n.º 2

Registado a 12/12/2026, **antes** da recolha confirmatória (prevista para 14/12/2026) e antes de qualquer análise dos dados confirmatórios. Quaisquer desvios a este plano serão declarados no relatório.

## Pergunta
Entre as empresas que o Google Maps mostra para um ofício numa capital de distrito, que características distinguem as que o Resumo de IA do Google, o ChatGPT e o Perplexity recomendaram no Barómetro n.º 2 (respostas recolhidas de 24/11 a 11/12/2026)?

## Piloto (já feito, declarado)
A 12/12/2026 fizemos um piloto com 4 perguntas (Évora e Leiria × eletricista e limpezas; 130 empresas no mapa). As hipóteses abaixo foram escritas depois desse piloto. Por isso, **as 4 perguntas do piloto ficam fora da análise confirmatória** e só entram na descrição exploratória.

## Amostra confirmatória
- 13 capitais com os três motores (Aveiro, Beja, Castelo Branco, Coimbra, Évora, Faro, Guarda, Leiria, Lisboa, Portalegre, Santarém, Setúbal, Viseu) × 6 ofícios (remodelações, eletricista, canalizador, pintura, telhados, limpezas) = 78 perguntas, menos as 4 do piloto = **74 perguntas**.
- Unidade: cada empresa na lista do Google Maps para «<ofício> <cidade>» (pt-PT, sem sessão), até ao fim da lista.
- Exclusões, decididas pela categoria do Maps **antes** de ver se a empresa foi recomendada: empresas de outro sector (ex.: oficina automóvel, reparação de televisores, sala de espectáculos, fornecedor de produtos). Lista de categorias aceites por ofício definida antes da correspondência.
- Recomendadas que não estão na lista do Maps: contadas e descritas à parte (onde estão, se têm ficha), fora do modelo principal.

## Variável dependente
- Principal: a empresa foi recomendada por pelo menos um dos três motores, na pergunta base dessa cidade e ofício.
- Secundárias: recomendada por cada motor em separado; recomendada pelos três.

## Hipóteses confirmatórias (direccionais)
- **H1** Estar entre as 5 primeiras da lista do Maps aumenta a probabilidade de ser recomendada.
- **H2** Ter 10 ou mais avaliações no Google aumenta a probabilidade de ser recomendada.
- **H3** Ter site próprio (não conta: redes sociais, agregadores de links, WhatsApp) aumenta a probabilidade.
- **H4** Ter o nome da cidade no título da página inicial aumenta a probabilidade (só entre empresas com site).
- **H5** Ter dados estruturados de empresa local (schema.org) **não** tem efeito relevante (esperamos razão de probabilidades entre 0,8 e 1,25), condicionado a ter site.

## Exploratórias (sem conclusão confirmatória)
Nota média (< 4,5 / ≥ 4,5), link telefónico, WhatsApp, página com a cidade no endereço, perguntas frequentes, número de páginas no sitemap, presença em diretórios (Fixando, Zaask, Habitissimo), diferenças entre motores.

## Análise
1. Para H1–H4: teste exacto de Fisher unilateral, com correcção de Holm para as 4 hipóteses (α = 0,05). Reportamos percentagens, razão de probabilidades e intervalo de confiança a 95 %.
2. H5: teste de equivalência (TOST) com limites 0,8–1,25 na razão de probabilidades.
3. Modelo: regressão logística com top-5 no Maps, log(1 + avaliações), site próprio e cidade no título, com efeitos fixos por pergunta (cidade × ofício). Erros-padrão agrupados por pergunta.
4. Regra de publicação: só publicamos como resultado um factor com p ajustado < 0,05 e pelo menos 30 empresas no grupo mais pequeno. O resto vai como exploratório ou não é publicado.

## Correspondência de nomes (empresa do Maps = empresa recomendada)
- Dupla codificação às cegas: dois avaliadores independentes (um humano assistido por IA e um segundo modelo de IA de outro fornecedor) decidem cada par sem ver a decisão do outro. Reportamos o acordo (kappa de Cohen). Desacordos decididos por um terceiro avaliador.
- Nomes genéricos (ex.: «Eletricista <cidade>») só contam como a mesma empresa se o site, o telefone ou a morada coincidirem.

## Limites conhecidos à partida
- O Maps é lido depois das respostas das IAs; as posições podem ter mudado.
- Correlação, não causa.
- Recolha a partir de Lisboa; a cidade vai escrita na pesquisa.
- Os nomes das empresas não são publicados; os ficheiros internos estão selados por SHA-256 (ver `selos.sha256`).

---
**English summary.** Pre-registration (12 Dec 2026, before confirmatory data collection) of a factor study on why AI assistants (Google AI Overviews, ChatGPT, Perplexity) recommended some local businesses over others listed on Google Maps, in 74 city × trade queries in Portugal. Directional hypotheses: top-5 Maps rank (H1), ≥10 Google reviews (H2), own website (H3) and city name in homepage title (H4) increase the odds of being recommended; LocalBusiness schema has no meaningful effect (H5, equivalence 0.8–1.25). One-sided Fisher tests with Holm correction, logistic regression with query fixed effects and clustered SEs, blind double coding of name matches with Cohen's kappa. A 4-query pilot informed the hypotheses and is excluded from confirmatory analysis.
