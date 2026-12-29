# O que 703 perfis do GitHub ensinam sobre um bom README

Pesquisa feita em 29/12/2026 para decidir o conteúdo e o visual deste perfil.

## Resposta curta

Não encontrei uma fórmula que aumente seguidores. Quase nenhum recurso visual teve efeito claro. Os sinais que apareceram são fracos, e foram usados aqui como orientação, não como prova.

## Amostra

Coletei pela API do GitHub os READMEs de três grupos:

- **95 perfis muito seguidos**, com mais de 5.000 seguidores
- **169 perfis de uma lista curada** de READMEs bem-feitos, a [awesome-github-profile-readme](https://github.com/abhisheknaiidu/awesome-github-profile-readme)
- **439 perfis de comparação**, com 3 a 40 seguidores, sorteados por data de criação da conta

## O que comparei

Medi tamanho, contato, links para projetos, imagens, badges, widgets, modo escuro, disponibilidade e proposta de valor. Comparei os grupos com ajuste por idade da conta e estrelas, e intervalos de confiança de 95% por bootstrap com 1.000 repetições.

## Resultados

- **Proposta de valor:** entre os perfis de comparação, dizer cedo o que a pessoa faz foi o único item associado a mais seguidores. A diferença é pequena: 0,030 em escala logarítmica, IC de 0,004 a 0,056.
- **Cartões de estatísticas:** aparecem em 31% dos perfis da lista curada e em 52% dos perfis de comparação. Com ajuste, 17 pontos a menos, IC de 0,4 a 31.
- **GIFs:** são mais comuns na lista curada, 26 pontos a mais, IC de 11 a 40. Isso pode refletir o gosto de quem montou a lista.
- **Links para três ou mais projetos:** aparecem em 31% dos muito seguidos e em 11% dos perfis de comparação. A diferença deixa de ser clara após o ajuste.
- **Modo escuro:** é raro em todos os grupos, de 3% a 6%, e um pouco menos comum entre os muito seguidos após o ajuste.
- **Contato, badges, tamanho e disponibilidade:** nenhuma diferença clara.

Também avaliei a aparência de 18 perfis da lista curada, com notas de 0 a 2 para clareza, hierarquia, prova de trabalho, contato e robustez. Os dois melhores abriam com quem a pessoa é e mostravam projetos selecionados com papel ou resultado. Vários dos demais tinham imagens externas quebradas.

## O que mudou neste perfil

- A primeira frase diz o que eu faço.
- Os projetos vêm antes da lista de tecnologias, com link para o site ou para o código.
- Não há cartões de estatísticas nem imagens de serviços externos.
- O contato aparece no começo e no fim. Isso é uma escolha de uso, não um resultado da pesquisa.

## Limites

- Visitas e contatos de recrutadores em perfis de outras pessoas não são públicos. Seguidores são uma medida indireta e não equivalem a contratações.
- A análise mostra associação, não causa. Com mais de 30 comparações, um ou dois resultados podem ser acaso.
- Os muito seguidos têm muito mais estrelas que os demais, o que deixa essa comparação imprecisa.
- Os recursos foram detectados por regras de texto, que podem errar em outros idiomas. As notas visuais são de um único avaliador, um modelo de IA.

## Leituras

- [Marlow e Dabbish, 2013](https://www.cs.cmu.edu/~xia/resources/Documents/Marlow-cscw13.pdf): como a atividade no GitHub entra em decisões de contratação
- [Venigalla e Chimalakonda, 2022](https://arxiv.org/abs/2206.10772v1): conteúdo de READMEs e popularidade de projetos
