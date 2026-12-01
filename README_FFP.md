# Redes do folclore organizado (1956--2025)

**Quem organizou o folclore? Congressos, instituições e dirigentes ao
longo de quase sete décadas.**

🌐 **[Explorar o estudo
online](https://oliveirapedrojoao.github.io/FFP/)**

## Sobre o projeto

Este projeto apresenta um estudo histórico e uma análise de redes sobre
as pessoas, instituições e estruturas que participaram na organização do
folclore português entre 1956 e 2025.

A investigação cruza comissões organizadoras de congressos de etnografia
e folclore com os órgãos sociais da Federação do Folclore Português
(FFP). Através de uma rede interativa, procura identificar
continuidades, ruturas, relações institucionais e padrões de renovação
das estruturas dirigentes.

O objetivo é tornar visíveis relações que se encontram dispersas por
programas de congressos, atas, listas de participantes, publicações
periódicas e registos institucionais.

## O que está a ser estudado

O estudo reúne vários momentos da história da etnografia e do folclore
organizado em Portugal:

-   **Braga, 1956:** I Congresso de Etnografia e Folclore.
-   **Santo Tirso, 1963:** Congresso Internacional de Etnografia.
-   **Vila do Conde, 1977:** congresso fundador da Federação do Folclore
    Português.
-   **Vila do Conde, 1978:** primeiro congresso da FFP.
-   **Coimbra, 1987:** II Congresso da FFP, através das respetivas atas.
-   **FFP, 1977--2025:** composição e evolução dos órgãos sociais da
    Federação.

A análise combina estas fontes para estudar as relações entre os
congressos e a Federação, bem como a composição e a renovação dos seus
órgãos dirigentes.

## Explorar o projeto

A aplicação está organizada em seis áreas principais:

1.  **Início** --- síntese das principais conclusões e indicadores do
    estudo.
2.  **Rede completa** --- exploração interativa das pessoas,
    instituições e ligações, com pesquisa, filtros por fonte, tipo e
    período, reprodução temporal e procura de caminhos entre nós.
3.  **Órgãos sociais da FFP** --- análise dos 17 mandatos entre 1977 e
    2025, dos presidentes e da renovação das equipas.
4.  **Poder e renovação** --- estudo dos núcleos dirigentes, das
    mudanças de liderança, dos percursos pelos cargos e da entrada das
    mulheres nos órgãos sociais.
5.  **Congressos** --- comparação das comissões de honra e análise dos
    participantes do II Congresso da FFP.
6.  **Método e dados** --- explicação das fontes, opções de
    identificação, limites da investigação e ficheiros disponíveis para
    descarregar.

## Principais questões de investigação

O projeto procura responder, entre outras, às seguintes perguntas:

-   Existem ligações entre os congressos de etnografia de 1956 e 1963 e
    o universo institucional da FFP?
-   Que pessoas participaram em diferentes momentos da organização do
    folclore?
-   Até que ponto os órgãos sociais da FFP se renovaram ao longo dos
    sucessivos mandatos?
-   Existiram núcleos dirigentes estáveis ou comunidades de influência?
-   Que percursos de cargos são mais frequentes dentro da Direção?
-   Quando começaram as mulheres a integrar os órgãos sociais e que
    posições alcançaram?
-   Como mudou a composição das comissões de honra antes e depois de
    1974?

## Metodologia

A investigação utiliza análise de redes, prosopografia e cruzamento de
fontes documentais.

### Construção da rede

A rede representa pessoas, instituições, congressos e outros elementos
documentais como nós. As relações entre eles são organizadas em
diferentes camadas de fonte, que podem ser ativadas ou desativadas na
aplicação.

Esta abordagem permite distinguir ligações diretamente documentadas de
relações acrescentadas por leitura analítica. Assim, é possível observar
como cada conjunto de fontes altera a estrutura da rede.

### Poder e renovação na FFP

Para estudar a evolução dos órgãos sociais, são construídas relações
entre pessoas que integraram o mesmo mandato. O peso das ligações
corresponde ao número de mandatos partilhados.

A análise inclui:

-   Identificação de núcleos através de *k-core*, com limiar de peso
    definido no estudo.
-   Deteção de comunidades através do algoritmo de Louvain ponderado,
    com semente fixa.
-   Comparação de períodos de liderança e renovação.
-   Classificação dos cargos por nível hierárquico.
-   Análise da presença das mulheres nos diferentes órgãos.

Os critérios e parâmetros são descritos na secção metodológica da
aplicação.

### Identificação de pessoas

A normalização de nomes permite reconhecer referências que podem
corresponder à mesma pessoa, apesar de surgirem com variantes ou formas
abreviadas em documentos diferentes.

Estas decisões são assinaladas no estudo. Quando a identificação não é
suficientemente segura, a ligação não é assumida ou fica explicitamente
indicada como hipótese a confirmar.

## Fontes documentais

O estudo cruza cinco grandes conjuntos de materiais:

-   Programa do I Congresso de Etnografia e Folclore, Braga, 1956.
-   Atas do II Congresso da Federação do Folclore Português, Coimbra,
    1987.
-   Separatas e materiais da *Revista de Etnografia*, relacionados com
    Santo Tirso, 1963.
-   Listas de participantes e elementos fornecidos para os congressos de
    1978 e 1963.
-   Registos dos antigos órgãos sociais publicados no site da Federação
    do Folclore Português, relativos ao período de 1977 a 2025.
-   Crónicas e textos da *Revista de Guimarães*, utilizados como fontes
    secundárias de contextualização.

As fontes e a sua contribuição para cada camada da rede são
identificadas na secção **Método e dados**.

## Dados para descarregar

A aplicação disponibiliza ficheiros para consulta, reutilização e
análise adicional:

  ------------------------------------------------------------------------
  Ficheiro                             Conteúdo
  ------------------------------------ -----------------------------------
  `redes_folclore_1956-2025.gexf`      Rede para exploração no Gephi

  `nos.csv`                            Nós, tipos, papéis e notas de
                                       identificação

  `ligacoes.csv`                       Ligações, anos, papéis, fontes e
                                       referências

  `orgaos_sociais_ffp_1977-2025.csv`   Transcrição dos órgãos sociais da
                                       FFP

  `participantes_1987.csv`             Participantes do II Congresso da
                                       FFP

  `comissoes_honra.csv`                Composição das comissões de honra

  `poder_pessoas.csv`                  Dados sobre mandatos, comunidades e
                                       percursos dos dirigentes
  ------------------------------------------------------------------------

Os ficheiros estão acessíveis na secção **Método e dados** da aplicação.

## Limites e cautelas de interpretação

A análise depende da informação que sobreviveu nos documentos
consultados e das decisões necessárias para cruzar fontes históricas.

Importa considerar que:

-   Algumas listas estão incompletas ou apresentam problemas de
    transcrição.
-   A identificação de pessoas com nomes semelhantes pode exigir
    confirmação documental.
-   A ausência de uma ligação na rede não prova necessariamente que não
    existiu uma relação histórica; pode refletir a falta de documentação
    disponível.
-   As camadas de leitura analítica são interpretações e devem ser
    distinguidas das ligações diretamente documentadas.
-   A análise dos órgãos sociais não abrange necessariamente todas as
    formas de influência técnica ou cultural na Federação. Por exemplo,
    o Conselho Técnico não está representado na lista de órgãos sociais
    usada nesta parte do estudo.
-   A codificação de género a partir do nome próprio é uma opção
    metodológica manual e carece de confirmação.
-   Os resultados devem ser lidos como uma reconstrução documental,
    sujeita a revisão à medida que surjam novas fontes.

A secção metodológica identifica casos concretos por confirmar e indica
pistas para aprofundar a investigação.

## Tecnologia e funcionamento

A aplicação é um site estático: funciona sem servidor e não necessita de
uma ligação à internet para apresentar os dados já incluídos no projeto.
A visualização da rede utiliza a biblioteca **D3**, distribuída com o
projeto, e os dados são disponibilizados em ficheiros JavaScript e
formatos abertos como CSV e GEXF.

O formato GEXF permite abrir a rede no **[Gephi](https://gephi.org/)**
para exploração e análise adicional.

## Aceder ao estudo

**<https://oliveirapedrojoao.github.io/FFP/>**

## Contributos e correções

Correções de nomes, referências documentais, datas, cargos ou ligações
entre pessoas são particularmente úteis para melhorar a investigação.

Ao propor uma correção, indica, sempre que possível:

-   A pessoa, instituição ou evento em causa.
-   A página ou documento que sustenta a correção.
-   A forma exata do nome ou da informação na fonte.
-   A ligação ou interpretação que deverá ser revista.

As sugestões podem ser apresentadas através das *Issues* ou de *Pull
Requests* deste repositório.

------------------------------------------------------------------------

*Projeto independente de investigação histórica e análise de redes sobre
a organização do folclore em Portugal. As relações e interpretações
apresentadas dependem das fontes consultadas e das opções metodológicas
explicitadas no estudo.*
