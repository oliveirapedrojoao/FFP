# O que está escrito

Uma leitura interativa dos programas das eleições gerais espanholas de
**29 de novembro de 2026**: as palavras que cada partido escolhe, os
temas a que dá prioridade e o que poderá significar uma maioria
parlamentar de PP--Vox.

🌐 **[Ver a aplicação
online](https://oliveirapedrojoao.github.io/29N_Electiones/)**

## Sobre o projeto

**O que está escrito** é um projeto de análise e visualização dos
programas eleitorais apresentados por onze partidos e forças políticas
espanholas. A aplicação permite explorar os documentos para além dos
títulos e das promessas mais divulgadas, comparando o vocabulário
utilizado, a importância atribuída a diferentes temas e as propostas
concretas.

O objetivo é tornar documentos políticos extensos mais acessíveis e
facilitar uma leitura comparativa, transparente e verificável.

## O que podes explorar

A aplicação está organizada em oito secções:

1.  **Os onze programas** --- enquadramento dos documentos analisados e
    dos critérios usados para agrupar os partidos.
2.  **As palavras** --- visualizações do vocabulário mais frequente nos
    programas, por bloco político e por partido.
3.  **O que separa os dois lados** --- palavras mais características dos
    programas da esquerda e da direita.
4.  **Onde cada bloco põe o peso** --- comparação da importância
    relativa de nove temas nos programas dos diferentes partidos.
5.  **Um governo PP--Vox: o que está no papel** --- análise de 24
    propostas dos programas do PP e do Vox, com citações dos documentos
    e comparação com posições de partidos de esquerda.
6.  **O que a maioria permite** --- explicação do que uma maioria
    parlamentar de 185 deputados pode aprovar e dos limites
    constitucionais aplicáveis.
7.  **O outro lado** --- apresentação de argumentos e posições de quem
    defende os programas da direita, para contextualizar o debate.
8.  **Como lemos os programas** --- descrição do método de análise, dos
    critérios de classificação e das suas limitações.

## Âmbito da análise

São considerados onze programas ou documentos eleitorais, organizados em
três grupos:

-   **Esquerda:** PSOE, Frente Amplio, Adelante Andalucía e EH Bildu.
-   **Direita:** PP e Vox.
-   **Centro-direita nacionalista/regionalista:** ERC, Junts, PNV, BNG e
    Coalición Canaria.

Os partidos nacionalistas e regionalistas são apresentados num grupo
separado para evitar que a sua inclusão automática num dos outros blocos
distorça a comparação.

Os documentos não são todos iguais em extensão, natureza ou língua. A
análise inclui textos em castelhano, catalão e galego. Dois documentos
têm enquadramentos eleitorais diferentes dos restantes: o documento de
Adelante Andalucía corresponde às eleições andaluzas e o de EH Bildu às
eleições gerais de 2023. Estas diferenças são assinaladas na aplicação.

## Metodologia

A análise combina tratamento quantitativo de texto com leitura e
classificação temática.

-   **Frequência de palavras:** são contabilizadas as palavras
    relevantes, removendo artigos, preposições e outras palavras
    funcionais.
-   **Comparação entre blocos:** as frequências são normalizadas por mil
    palavras e os programas têm o mesmo peso dentro de cada bloco, para
    evitar que documentos mais longos dominem os resultados.
-   **Palavras características:** a identificação das palavras mais
    associadas a cada bloco usa *log-odds* com prior de Dirichlet
    informativo, seguindo Monroe, Colaresi e Quinn (2008).
-   **Classificação temática:** nove temas são identificados através de
    um dicionário de raízes e termos nas línguas dos documentos.
-   **Verificação de citações:** as citações apresentadas na análise das
    propostas são procuradas nos PDFs de origem. A aplicação indica a
    proposta e a página para permitir a confirmação.
-   **Análise parlamentar:** a secção sobre maiorias distingue a maioria
    absoluta de 176 deputados da maioria de três quintos (210 deputados)
    necessária para determinadas reformas constitucionais.

A metodologia é explicada com mais detalhe na própria aplicação,
incluindo um exemplo passo a passo.

## Princípios e limitações

Este projeto procura distinguir entre o que os documentos dizem, o que
os dados permitem comparar e a interpretação feita durante a análise.

É importante ter em conta que:

-   A frequência de uma palavra não equivale à importância política ou
    ao impacto de uma proposta.
-   A classificação temática depende de um dicionário de termos e
    raízes; é uma opção metodológica explícita, não uma medida neutra.
-   Os programas diferem em tamanho, detalhe e natureza.
-   A comparação linguística exige cuidados: palavras de línguas
    diferentes não são agregadas nas mesmas nuvens de palavras.
-   A seleção das 24 propostas e a avaliação da sua proximidade são
    classificações analíticas.
-   Os programas eleitorais não são leis nem garantem que as propostas
    sejam implementadas.
-   Uma maioria parlamentar pode aprovar determinadas leis, mas está
    sujeita à Constituição, ao Tribunal Constitucional e ao direito da
    União Europeia.
-   Os lugares parlamentares referidos na aplicação são apresentados
    como uma contagem provisória da noite eleitoral.

A aplicação deve ser entendida como uma ferramenta de exploração e
comparação documental, não como uma previsão eleitoral nem como uma
classificação definitiva dos partidos.

## Fontes

A análise parte dos PDFs dos programas e documentos publicados pelos
próprios partidos. As citações são mantidas na língua original e
acompanhadas da referência à proposta e à página, sempre que aplicável.

A aplicação inclui também fontes externas de enquadramento e
contextualização, identificadas na secção **Fontes externas**.

## Aceder ao projeto

A versão publicada está disponível em:

**https://oliveirapedrojoao.github.io/29N_Electiones/**

## Contributos e correções

A transparência e a possibilidade de verificação são parte central deste
projeto. Sugestões, correções de referências, problemas de interpretação
ou propostas de melhoria são bem-vindos através das *Issues* ou de *Pull
Requests* deste repositório.

Ao reportar uma incorreção, indica, sempre que possível, a secção da
aplicação, o partido/documento em causa e a página ou fonte que permite
verificar a correção.

------------------------------------------------------------------------

*Projeto independente de análise documental e visualização de programas
eleitorais. As interpretações e classificações apresentadas são da
responsabilidade do projeto e não representam posições oficiais dos
partidos analisados.*
