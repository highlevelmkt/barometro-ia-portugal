# Barómetro HLM n.º 3: quem as IAs recomendam na sua cidade (Portugal, Janeiro de 2027)

**Pré-registo. Registado a 29/12/2026, antes da recolha, que começa a 12 de Janeiro de 2027.** Qualquer desvio a este plano será declarado no relatório.
Autor: High Level Marketing (HLM), agência que vende sites e SEO a empresas destes ofícios. Temos interesse comercial no tema. Edições anteriores: https://doi.org/10.5281/zenodo.25138096.

## Perguntas do estudo
1. Que percentagem das empresas recomendadas aparece em duas ou mais IAs, e em todas?
2. Quando se faz a mesma pergunta ao ChatGPT em três dias diferentes, quantas empresas se repetem nos três?
3. O que mudou desde a edição n.º 2 (Novembro e Dezembro de 2026)?

## Recolha
- 18 capitais de distrito × 6 ofícios (remodelações, eletricista, canalizador, pintura, telhados, limpezas) = 108 perguntas, com o texto igual ao das edições anteriores.
- **Google (Resumo de IA), ChatGPT e Gemini:** uma resposta por pergunta a 12/01. **ChatGPT:** mais uma a 14/01 e outra a 16/01. Recolhidas por um fornecedor de dados (DataForSEO). O Google é perguntado de São Domingos de Rana; ChatGPT e Gemini com a localização «Portugal».
- **Perplexity:** uma resposta por pergunta, de 12 a 15/01, no browser, com uma conta gratuita com sessão iniciada.
- Total previsto: 648 respostas. Uma resposta que falhe é repetida; se continuar a falhar, é declarada como falha e não como «sem recomendação».

## Piloto (já feito, declarado)
A 29/12/2026, antes deste registo, fizemos um teste de 40 respostas: 10 perguntas (Lisboa, Porto, Leiria, Setúbal e Aveiro × remodelações e eletricista) ao Google, ao Modo IA do Google, ao ChatGPT e ao Gemini. Serviu para testar o programa e afinar as regras que tiram os nomes das respostas. Essas respostas, e alguns pedidos técnicos soltos do mesmo dia, **não entram nos resultados**; as 10 perguntas voltam a ser feitas em Janeiro, com as outras.

## O que conta como empresa recomendada
Empresa ou profissional apresentado em linha própria na resposta. Não contam directórios e plataformas, nem nomes citados só como exemplo dentro de um directório. Os nomes são propostos por um programa e revistos por dois codificadores independentes, sem verem o trabalho um do outro; publica-se o grau de acordo (kappa) e um terceiro desempata.

## Medidas
- **Principal, comparável com o n.º 2:** percentagem de empresas em 2 ou mais das três IAs (Google, ChatGPT, Perplexity) e nas três, só nas perguntas a que as três responderam. No ChatGPT usa-se a resposta de 12/01.
- **ChatGPT em três dias:** percentagem de empresas presentes nas três rondas e percentagem presente só numa; semelhança média (Jaccard) entre rondas.
- **Gemini:** as mesmas medidas com quatro IAs, em quadro separado.
- **Mudança desde o n.º 2:** semelhança entre edições. No ChatGPT compara-se com a semelhança entre as três rondas; nas outras é apenas indicativa.
- Margens a 95 % por reamostragem de cidades inteiras (1 000 repetições). Nada se publica sobre grupos com menos de 30 empresas.
- Qualquer outra análise é marcada como exploratória.

## Comparabilidade
O n.º 2 foi recolhido no browser; aqui três IAs vêm por um fornecedor. A 29/12/2026 fizemos 10 perguntas ao ChatGPT pelas duas vias, no mesmo dia: semelhança média de 0,72, contra 0,67 do ChatGPT consigo próprio em dias diferentes na edição n.º 1. **Google:** a comparação está por fechar, porque o browser foi bloqueado. Se não se fechar, ou se a semelhança ficar abaixo de 0,38, os resultados do Google não são comparados com os do n.º 2.

## Limites declarados
- Google, Gemini e Perplexity são perguntados uma só vez: parte do que mostram é acaso. Na edição n.º 1, em três dias iguais, 69 % das empresas do Perplexity e 40 % das do Google só apareceram num dia (10 perguntas).
- O fornecedor lê páginas de forma automática, o que os termos das plataformas podem restringir.
- O Gemini nunca foi comparado com o browser.
- Não medimos a qualidade das empresas. Ser recomendada não quer dizer ser melhor.

## Ética e dados
Nenhum nome de empresa é publicado. Os clientes da HLM são contados à parte e o resultado principal é também calculado sem eles. Os dados agregados e o código de análise são publicados com o estudo.
