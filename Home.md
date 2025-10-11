Esta wiki apresenta as informações técnicas para a manutenção
e o preenchimento dos Documentários da Arquitetura Tradicional.
Se faz parte da equipe do projeto de pesquisa,
gostaria de contribuir com o conteúdo do projeto,
ou gostaria de se inspirar no nosso trabalho para montar o seu próprio projeto,
veio ao lugar certo!


## Antes de começar

Há diversas modalidades de colaboração
se tem vínculo formal com o projeto,
se tem conhecimento sobre arquitetura tradicional,
ou ainda se domina os sistemas de informação
que estruturam os sites dos Documentários.

- 💬 [**Discussões**] são um fórum geral para
  trocar ideias, tirar dúvidas (sobretudo de conteúdo)
  e fazer propostas de inclusão de dados,
  ou ainda oferecer apoio para o projeto.
  Para postar nas discussões,
  basta [criar uma conta gratuita no GitHub] —
  e se for docente ou discente de uma escola ou universidade,
  pode [criar uma conta educacional] com alguns recursos a mais.

[**Discussões**]: https://github.com/arqtrad/arqtrad.github.io/discussions

[criar uma conta gratuita no GitHub]: https://github.com

[criar uma conta educacional]: https://github.com/education

- 🗺️ No **[[Roteiro|1 Roteiro]]** do projeto encontrará os objetivos imediatos
  a serem vencidos na implantação do projeto, bem como
  a visão de longo prazo que orienta o nosso trabalho.

- 🗂️ O projeto está dividido em vários
  **repositórios** listados na [página principal].
  Cada repositório abriga um aspecto do projeto:
  seja um documentário individual, seja
  recursos de apoio, como estilos ou
  vocabulários controlados.
  Em cada repositório, encontrará instruções específicas
  para aquele tipo de conteúdo, e exemplos de código.

[página principal]: https://github.com/arqtrad

- 📚 No [**Zotero**] temos a biblioteca pública do projeto,
  onde pode ver todas as referências que utilizamos.

[**Zotero**]: https://www.zotero.org/groups/2495935/arquitetura_tradicional_luso-brasileira/


## Conteúdo

Este projeto se dedica a documentar a arquitetura tradicional
no mundo de cultura portuguesa, a começar pelo Brasil.
O conceito de "tradicional" e o de "cultura portuguesa"
que adotamos é intencionalmente amplo,
e permite abarcar adaptações vernaculares da modernidade
assim como tradições de outras origens que se encontrem
em territórios outrora colonizados por Portugal.

Atualmente temos os seguintes módulos ativos:

- [Apresentação do projeto](https://github.com/arqtrad/arqtrad.github.io);
- [Documentário de casas](https://github.com/arqtrad/casa);
- [Documentário da arquitetura cívica](https://github.com/arqtrad/arquitetura-civica).

Outros módulos, como o de vocabulário controlado e o de cidades,
serão ativados em tempo.


## Sistemas de informação

Atualmente, os Documentários utilizam os seguintes sistemas
para a estruturação e apresentação do conteúdo:

- 🎈 [Eleventy](https://11ty.dev) para renderização dos sites;
- 🥾 [Bootstrap](https://getbootstrap.com) como base para os estilos de apresentação dos sites;
- 🗺️ [Leaflet.js](https://leafletjs.com/) para apresentação dos mapas;
- ⏳ [Knightlab TimelineJS 3](https://timeline.knightlab.com/) para apresentação das linhas do tempo;
- 🇺🇳 [Country Code Emoji](https://www.npmjs.com/package/country-code-emoji) para mostrar emojis com as bandeiras nacionais;
- 📜 [js-yaml](https://www.npmjs.com/package/js-yaml) para tornar os metadados mais legíveis;
- 📊 [csv-parse](https://www.npmjs.com/package/csv-parse) para ler tabelas;
- 📝 [Pandoc](https://pandoc.org) e [node-pandoc](https://www.npmjs.com/package/node-pandoc) para formatar o texto das fichas;
- 🪢 [Node.js e NPM](https://www.npmjs.com/) para gerenciar tudo isso e mais alguns plugins.

