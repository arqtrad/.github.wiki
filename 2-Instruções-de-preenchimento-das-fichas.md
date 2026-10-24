## Orientações gerais

Todas as fichas dos projetos dos Documentários da arquitetura tradicional são 
arquivos de texto sem formatação, que podem ser criados e editados em programas 
como o Notepad++, Sublime Text, ou Zettlr, entre muitos outros.
Elas podem, também, ser criadas e editadas diretamente online no repositório do 
GitHub.

> :warning: As fichas **não** devem ser criadas nem editadas em processadores 
> de texto formatado, tais como Microsoft Word, Google Docs, ou LibreOffice.

A ficha se divide em dois blocos :
um bloco de metadados delimitado por linhas contendo apenas três hífens `---` e 
um bloco de conteúdo com texto livre.

Os metadados são formatados segundo a especificação [YAML].
O conteúdo é formatado segundo a especificação [Markdown],
e pode incluir formatação específica do [Pandoc].

Quanto às informações que devem ser inseridas na ficha,
(quase) todos os campos são definidos pela especificação [LIDO] e,
na medida do possível, têm uma equivalência com o [DublinCore].

Na medida do possível, buscamos também adequar o conteúdo das fichas às normas 
de preenchimento das fichas de Cadastro (M301, M302) do
Sistema Integrado de Conhecimento e Gestão ([SICG]) do
Instituto do Patrimônio Histórico e Artístico Nacional (IPHAN).

[YAML]: https://www.yaml.info/learn/index.html

[Markdown]: https://programminghistorian.org/pt/licoes/introducao-ao-markdown

[Pandoc]: https://programminghistorian.org/pt/licoes/autoria-sustentavel-texto-simples-pandoc-markdown

[LIDO]: https://icom-documentation.mini.icom.museum/working-groups/lido/lido-overview/

[DublinCore]: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/

[SICG]: https://sicg.iphan.gov.br/sicg/manual/manual.html


## Antes de começar

Para contribuir com os Documentários da Arquitetura Tradicional, você ou
o seu grupo de pesquisa precisa ter sua própria versão dos repositórios.

Comece aprendendo um pouco sobre como trabalhar com controle de versão no Git e 
no GitHub, estudando
[estes tutoriais em português](https://programminghistorian.org/pt/licoes/git-ferramenta-metodologica-projetos-historia-1)
no site [Programming Historian].
Em Windows ou MacOS, o jeito mais fácil de trabalhar com repositórios de dados 
no GitHub é instalando o [GitHub Desktop].
No Linux, há outras opções, como o [SmartGit]
(também disponível para Windows e MacOS).

Em seguida, precisa **bifurcar** (fork) o repositório no qual vai trabalhar, 
provavelmente à partida o repositório da
[Casa tradicional](https://github.com/arqtrad/casa/),
usando o botão `Fork 🔽` como ilustrado abaixo :

<img alt="Captura de tela" src="https://github.com/user-attachments/assets/6c22dcec-b8e1-4688-a504-d9ea640bdc43" />

A partir daí, pode trabalhar livremente na sua própria cópia do repositório,
usando as ferramentas `🔄 Sync fork` e  `⤴️ Contribute` para, respectivamente, 
obter periodicamente atualizações *vindas do* repositório principal e
propor as suas contribuições *para o* repositório principal.

<img alt="Captura de tela" src="https://github.com/user-attachments/assets/25905e40-99ef-4b23-b33e-cfe586c41001" />

<img alt="Captura de tela" src="https://github.com/user-attachments/assets/b5f6ef50-c122-4f01-8ec9-b16207a9b63d" />

Poderá então abrir uma solicitação de integração das suas alterações
ao repositório principal (**pull request**):

<img alt="Captura de tela" src="https://github.com/user-attachments/assets/56de1236-6fa0-47f3-9e94-06218dace0a8" />

Se não estiver à vontade para manipular diretamente os repositórios do GitHub, 
sempre pode contribuir informações, sugestões ou desejos no
[Fórum de discussão] deste projeto de pesquisa.
Se tiver contribuições pontuais sobre fichas específicas, formatos ou lacunas, 
pode também abrir uma [*issue* no repositório da Casa].


## Modelo de ficha com instruções e comentários

Observe como exemplo de ficha (quase) completamente preenchida a
[Casa dos Sete Candeeiros].

Em caso de dúvidas quanto à formatação da ficha, observe as informações acerca 
da especificação [YAML].

Todos os grupos que começam com um hífen `-` são listas que podem
conter qualquer número de linhas ou blocos.

A ordem dos blocos não é importante, mas a hierarquia dentro de cada
bloco e a indentação de dois espaços por nível hierárquico, sim.

O caractere `#` indica o início de um comentário, que prossegue
até o final da linha.
Os comentários e as linhas que contêm apenas comentários
devem ser apagados das fichas preenchidas.

Campos não preenchidos também devem ser apagadas das fichas.

<details>
  <summary>Nas seções abaixo, clique nas setas :arrow_forward: para abrir as 
  instruções de preenchimento.</summary>
</details>


### Metadados

<details>
  <summary>Cabeçalho :</summary>

O bloco de metadados começa com uma linha contendo apenas três hifens,
sem nenhuma linha em branco no início do arquivo.

Não deixe linhas em branco *dentro* do bloco de metadados.

* :id: O campo `author` deve ser preenchido com o código [ORCiD] de quem 
  preencheu originalmente a ficha ;
* :calendar: O campo `date` deve ser preenchido com a data no formato ISO–8166, 
  ou seja, AAAA-MM-DD.

</details>

```yaml
---
author:
date:
```

#### Grupo 1 : identificação (obrigatório)

<details>
  <summary>Título preferencial :</summary>

:label:
Um objeto é obrigatoriamente conhecido por um nome preferencial : `title`.
Se a edificação não tiver nome próprio, usar como título o endereço
na forma "Casa à rua Tal, 111".

</details>

```yaml
title: ""
```

<details>
  <summary>Tipo de título :</summary>

O campo `title_type` pode ter um dos valores seguintes,
definidos pelo DublinCore.
O tipo padrão é `descriptive`, e pode ser omitido neste caso :

- descriptive
- brandName
- cited
- creator
- former
- inscribed
- owner
- popular
- repository
- translated
- other

</details>

```yaml
title_type: "descriptive"
```

<a name="source" />
<details>
  <summary>Bibliografia para o título :</summary>

:books: A fonte do título `title_source` é opcional ;
um título pode ser atestado em mais de uma fonte, por isso este campo é uma 
lista de itens (cada item começa com um hífen).

Se a fonte for cadastrada, o campo `refid` deve conter a chave de citação 
(`citation key`) que consta do registro bibliográfico na biblioteca do nosso 
projeto de pesquisa no [Zotero].
Em geral, a chave de citação é o DOI ou ISBN da publicação, mas pode ser 
diferente.

Se necessário, incluir no campo `note` uma especificação adicional, como o 
número da página da referência bibliográfica de onde a informação foi extraída.

Todos os campos `bibliographic_citation` no restante da ficha devem ser preenchidos do mesmo 
modo. (Equivalente DublinCore: `bibliographiCitation`)

</details>

```yaml
bibliographic_citation:
  - refid: ""
    note: ""
```

<details>
  <summary>Títulos alterativos (opcional) :</summary>

O bloco `titles` permite cadastrar outros nomes pelos quais a edificação será 
eventualmente conhecida.
É uma lista opcional de itens, e se existir, os campos de cada item da lista 
devem ser preenchidos como os do título principal.

O campo `display` de cada item contém o texto do título (nome).

Este bloco pode ser omitido por completo se não houver títulos alternativos.

</details>

```yaml
alt_name:
  - type: ""
    title_preference: ""
    display: ""
    bibliographic_citation: ""
```

<details>
  <summary>:id: Código de identificação</summary>

Cada edificação terá um identificador gerado a partir do seu 
georreferenciamento usando Open Location Code ("PlusCode").
Este identificador usa o campo `id`,
que será gerado automaticamente pelo programa WASTH.

**Não é necessário** cadastrar o `id` manualmente na ficha.

</details>

<a name="identifiers" />
<details>
  <summary>Outros identificadores :</summary>

  Caso esta edificação esteja cadastrada em outras bases de dados (por exemplo, 
  [SICG], [SIPA], [HPIP], [iPatrimonio], etc.), pode preencher a lista 
  `identifiers` como segue.

  :clipboard:
  O conteúdo de cada bloco é uma lista recuada em dois espaços com respeito à 
  categoria superior.
  Seus itens são :

  * `refid` é o único campo obrigatório de cada item da lista : representa o 
    identificador do conceito no vocabulário controlado ou no repositório de 
    origem — normalmente será uma URI (um link para a página web do termo), mas 
    pode ser uma referência local compatível com RDF ;
  * `type` é o tipo de referência : pode ser `uri` (padrão), `iri` ou `local` — 
    se estiver em dúvida, omita esta linha ;
  * `display` pode ser usado caso precise representar textualmente o termo 
    referenciado no `refid` de modo diferente do título preferencial que esse 
    termo tem no vocabulário controlado ;
  * `source` é opcional e permite citar uma lista de referências bibliográficas 
    que validem a inclusão deste termo, tal como explicado para as 
    [fontes dos títulos](#source).

</details>

```yaml
identifiers:
  - type: "uri"
    display: ""
    refid: ""
    source:
```

<details>
  <summary>:memo: Descrição sucinta :</summary>

Uma breve caracterização da edificação quanto à sua tipologia, estilo ou 
caracterização construtiva, e data de construção.
Não deve exceder 200 toques.

</details>

```yaml
excerpt: ""
```


#### Grupo 2 : tipologia (obrigatório)

<details>
  <summary>Tipo de obra</summary>

:houses:
O grupo `work_type` é definido pela especificação [LIDO] como a categorização 
básica do objeto, a ser preenchida usando o nosso vocabulário controlado.
Há sete tipos na terminologia [object workType_type].

[object workType_type]: http://terminology.lido-schema.org/objectWorkType_type

Deve incluir, em geral, um item para cada um dos sete tipos
(mas é possível, e às vezes necessário, cadastrar mais de um item).

A estrutura de cada item está exemplificada sob o tipo `use`.
O campo `source` deve ser formatado como já explicado para `title_source`.

</details>

```yaml
work_type:
  condition:
  form:
  function:
  context:
  material_tech:
  subject_type:
  use:
```

<a name="work_types" />
<details>
  <summary>:card_index_dividers: O que informar em cada um dos sete 
  blocos ?</summary>

As terminologias a serem usadas para preencher cada campo devem ser extraídas 
do nosso [vocabulário controlado].

* `condition` equivale aos campos do [SICG] "estado de preservação" e "estado 
  de conservação" ;
* `form` designa uma tipologia formal ;
* `function` designa um dos sete tipos de propósitos concebidos por C. William 
  Westfall e Samir Younés (excepcionalmente, a edificação pode representar mais 
  de um propósito) ;
* `context` designa a situação de implantação da edificação, por exemplo se 
  está em contexto urbano ou rural, isolada ou em correnteza...
* `material_tech` refere-se à caracterização construtiva geral da edificação ;
* `subject_type` é o único bloco opcional desta seção : ele indica, se houver, 
  uma classificação iconográfica mais específica do que `form` ou `function` ;
* `use` é propriamente a(s) classificação(ões) de usos do solo ou atividades 
  predominante(s) na edificação atualmente.

:clipboard:
O conteúdo de cada bloco é uma lista semelhante à do grupo 
[`identifiers`](#identifiers).

</details>

```yaml
work_type:
  condition:
    - refid: ""
      type: "uri"
      display: ""
      source:
```

<details>
  <summary>Classificação</summary>

> :question: Ainda não implementamos o bloco `objectClassification` do LIDO.
> Talvez ele não seja relevante para o documentário de arquitetura doméstica,
> e não é obrigatório no padrão [LIDO] nem no perfil de aplicação para 
> arquitetura.

</details>


#### Grupo 3 : localização (obrigatório)

Este bloco corresponde à terminologia do [DublinCore] `coverage > spatial`.
Na especificação [LIDO], a localização física de um bem se confunde com a sua 
inserção institucional (repositório).
Na formatação da nossa ficha, tentamos desfazer essa confusão separando o 
georreferenciamento e o repositório em blocos diferentes.

Ele inclui informações de georreferenciamento, nomes históricos de lugares e 
repositórios ou conjuntos aos quais pertence a edificação (por exemplo, um 
conjunto urbano tombado / classificado).

As informações de localização, especialmente o georreferenciamento,
são indispensáveis para espacializar todos os demais atributos da ficha.

##### Endereçamento

Veja o [[Tutorial de georreferenciamento]] para maiores detalhes sobre como 
obter e usar dados de georreferenciamento.

<details>
  <summary>:globe_with_meridians: Como georreferenciar a edificação</summary>

A edificação DEVE ser georreferenciada segundo um ponto e, opcionalmente,
PODE ser georreferenciada segundo o polígono da sua projeção.
Em ambos os casos, DEVE ser indicado o tipo de locação :

`site:`
: designa a localização real, atual da edificação — é o que será usado em quase 
todos os casos ;

`former_site:`
: Indica que a edificação não se encontra mais no local indicado, seja porque 
foi deslocada ou demolida ;

`intended:`
: Sinaliza que a edificação devia ocupar um certo local, mas não chegou a ser 
construída ;

`other:`
: Para casos não contemplados em nenhuma das categorias acima.

`former_site`, `intended` e `other` recebem uma lista de lugares formatados
do mesmo modo que o grupo `site`.

:mailbox_with_no_mail:
O campo `display` deve ser usado para cadastrar o endereço postal completo da 
edificação. Para quebra de linha, deixe uma linha em branco.

:link:
O campo `place` contém uma única referência ao nosso [vocabulário de lugares].
As instruções de preenchimento são as mesmas que para os
[tipos de obra](#work_types) mas, em geral, não precisa de bibliografia.

</details>

```yaml
spatial:
  site:
    display: ""
    name:
      type: "uri"
      refid: ""
      display: ""
  former_site:
    - display: ""
      ...
```


##### Georreferenciamento

<details>
  <summary>:1234: Como indicar as coordenadas da edificação :</summary>

Releia o [[Tutorial de georreferenciamento]] antes de prosseguir.

* Preencher OBRIGATORIAMENTE as linhas `lat` e `lon` com as respectivas 
  coordenadas de latitude e longitude, em graus decimais usando PONTO em vez de 
  vírgula para separar as casas decimais ;
* Caso a `alt` seja conhecida, pode ser preenchida também, senão omitida ;
* `zoom` também é opcional : ele é usado para visualizar o mapa mais de longe 
  se a precisão das coordenadas for baixa (o padrão, se omitido, é 13, o mínimo 
  é 0 e o máximo é 18).
* `source` permite informar a origem dos valores das coordenadas — observe que, 
  neste caso, não usamos a formatação bibliográfica e sim a referência a um 
  repositório, preferencialmente online.

A fonte preferencial de autoridade para o georreferenciamento é um órgão 
público, por exemplo o IPHAN no Brasil (usando as coordenadas informadas no 
[SICG]) ou a DGMN em Portugal (usando as coordenadas informadas no [SIPA]).

Caso não haja georreferenciamento oficial, usar uma planta cadastral municipal 
georreferenciada ou, na falta desta, o [Global Building Atlas].
Nesses casos, para se obter as coordenadas de georreferenciamento,
é preciso usar um Sistema de Informações Geográficas da sua preferência.

Como exemplo, no [QGIS], isso pode ser feito seguindo as instruções abaixo :

1. Sempre projetar o mapa usando EPSG:4326 (WGS84) ;
2. Selecionar o polígono da edificação na camada da planta cadastral ou do 
   Global Building Atlas ;
3. Usar a ferramenta `Get WKT` para obter as coordenadas do polígono (`extent`) 
   com a opção `Get JSON` — copiar apenas os colchetes `[[[ ]]]` e os valores 
   numéricos dentro deles ;
4. Rodar o comando do menu `Vector > Geometry Tools > Centroids` para obter as 
   coordenadas do ponto (`location`) — ele vai criar uma camada temporária com 
   o ponto no centróide do polígono selecionado ;
5. Usar novamente a ferramenta `Get WKT` para visualizar as coordenadas,
   copiar os valores e colar na ficha com o grau de precisão (casas decimais) 
   desejado.

Como exemplo abaixo, indicamos como fonte dos dados o SICG do Iphan para a 
locação (ponto) e o Global Building Atlas para o polígono.

</details>

```yaml
spatial:
  site:
      ...        # Detalhes omitidos, ver acima.
    location:
      lat: -12.975915665500011
      lon: -38.511749804
      alt:
      zoom:
      source:
        type: "corporate"
        name:
          refid: "https://sicg.iphan.gov.br/sicg/bem/visualizar/159"
          display: "IPHAN SICG BA-2927408-BI-ED-00020"
    extent:
      type: "Polygon" # Polygon ou MultiPolygon
      coordinates: ""
      source:
        type: "corporate"
        name:
          refid: "https://huggingface.co/datasets/zhu-xlab/GBA.LoD1"
          display: "Global Building Atlas LoD1"
```


##### Nomes históricos de lugares

O campo `location_historic` se refere a designações alternativas
ou jurisdições antigas para o mesmo local, NÃO à localização
original de uma construção fisicamente deslocada
(para tanto, cadastrar outra localização do tipo `formerSite`).
Preencher apenas caso a nomenclatura seja relevante, por
exemplo para nomear as antigas províncias de Portugal ou
o Oeste da Bahia, que originalmente pertencia a Pernambuco,
ou ainda se for relevante informar uma região física.

```yaml
location_historic:
  - type: "corporate"
    name:
      type: "uri"
      refid: ""
      display: ""
```


##### Repositórios

<details>
  <summary>O que são repositórios e como cadastrar</summary>

  Usamos repositórios para indicar a inclusão da edificação em perímetros de 
  sítios do patrimônio cultural, etc.

  Os repositórios devem ser cadastrados de modo semelhante às informações de 
  georreferenciamento, usando o tipo `other`.

</details>

```yaml
repository:
  - type: "other"
    display: ""
    source:
```

#### Grupo 4 : informações descritivas (opcional)

Os blocos de informação abaixo podem ser usados para detalhar a descrição da 
edificação, caso os dados estejam disponíveis e haja capacidade operacional 
para os incluir.

O campo [DublinCore] `format` concentra informações sobre a materialidade do 
objeto : suas dimensões (`extent`) e composição (`medium`).


##### Inscrições

<details>
  <summary>Incluir inscrições pertencentes à edificação e epigrafia</summary>

  Marcas, símbolos ou textos gravados na edificação, especialmente aqueles 
  referentes à estrutura como um todo e não específicos a alguma de suas 
  partes.
  Não usar para iconografia.

  Tipos de inscrição :

  * `signature`
  * `mark`
  * `caption`
  * `date`
  * `text`
  * `translation`
  * `other`

  Observar as especificações do [VRA Core] para a definição de cada tipo.

  A descrição da inscrição informa local, dimensões e características.
  Os tipos de descrição podem ser extraídos da hierarquia Getty:
  <http://vocab.getty.edu/page/aat/300220469>

</details>

```yaml
inscriptions:
  - type: "text"
    transcription:
      - lang: ""
        text: ""
    description:
      - display: ""
        type: "uri"
        refid: ""
        source:
```


##### Dimensões

<details>
  <summary>:straight_ruler: Como cadastrar as medidas :</summary>

  O campo `display` permite uma representação textual das medidas da 
  edificação, caso não seja possível cadastrar medidas individuais com 
  precisão, ou seja preciso maior flexibilidade para explicar as dimensões.

  O campo `measurements` admite uma lista de medidas com os campos :

  * `type` (obrigatório) designa a natureza da medida : largura, altura, área, 
    etc. — usar um dos [tipos de dimensões](https://www.getty.edu/vow/AATHierarchy?find=&logic=AND&note=&page=1&subjectid=300226820)
    do Art and Architecture Thesaurus do Instituto Getty (AAT) ;
  * `value` (obrigatório) valor numérico, usar ponto como separador decimal ;
  * `unit` (obrigatório) uma `uri` remetendo a uma unidade na
    [hierarquia de unidades de medida](https://www.getty.edu/vow/AATHierarchy?find=&logic=AND&note=&page=1&subjectid=300379096)
    do AAT, ou do nosso próprio [vocabulário controlado] ;
  * `extent` (opcional) indica a parte do objeto que está sendo medida — por 
    exemplo, se a altura é até a linha de coroamento ou até a cumeeira, etc. — 
    usar a `uri` de um vocabulário controlado ;
  * `qualifier` (opcional) indica que as medidas são aproximadas : usar um 
    [qualificador do AAT](https://www.getty.edu/vow/AATHierarchy?find=&logic=&note=&page=1&subjectid=300435720) ;
  * `shape` (opcional) caso relevante, indicar a forma do elemento medido 
    usando a [lista de formas do AAT](https://www.getty.edu/vow/AATHierarchy?find=&logic=AND&note=&page=1&subjectid=300056273) ;

</details>

```yaml
format:
  extent:
    display: ""
    measurements:
      - type: ""
        value:
        unit:
        extent:
          type: "uri"
          refid: ""
          display: ""
        qualifier:
          type: "uri"
          refid: ""
          display: ""
        shape:
          type: "uri"
          refid: ""
          display: ""
        source:
          - refid: ""
            note: ""
            display: ""
```


##### Materiais e técnicas

<details>
  <summary>:bricks: Como informar materiais e técnicas :</summary>

  Usar discernimento para identificar sistemas, materiais e técnicas que 
  interessam ao conhecimento da edificação no seu conjunto, não a partes menos 
  extensas ou pouco importantes.

  Os itens das listas de `material` e `technique` DEVEM usar o nosso
  [vocabulário controlado].

  Os materiais e técnicas podem se referir a (`type`) :

  * `medium`
  * `support`
  * `other`

  Essa distinção é especialmente relevante no caso de revestimentos, como 
  estuques, azulejos ou pinturas decorativas, por oposição à base sobre a qual 
  eles são aplicados.

</details>

```yaml
format: # Repetido apenas para dar maior clareza ao recuo dos itens.
  medium:
    display: ""
    material:
      - type: "support"
        concept:
          type: "uri"
          refid: ""
        extent:
        source:
    technique:
```


#### Grupo 5 : cronologia (opcional)

<details>
  <summary>:hourglass: Linha do tempo</summary>

  Instruções gerais de formatação da linha do tempo :
  <https://timeline.knightlab.com/docs/json-format.html>

  Acrescentamos à estrutura de dados do TimelineJS3 alguns campos do [LIDO].

  O LIDO prevê um único campo de texto, mas o TimelineJS3 divide em
  `headline` e `text`.
  É obrigatório preencher um dos dois.
  Além disso, `display_date` faz parte do campo <lido:displayEvent>.

  O campo `href` é opcional e diz respeito, principalmente, a
  eventos famosos que estejam cadastrados numa base como o Wikidata.

  O campo `type` deve ser preenchido com a URI de um dos tipos de eventos 
  previstos em <http://terminology.lido-schema.org/eventType>.

  O campo `actor_role > display` pode conter o texto que nomeia e descreve a 
  atuação de uma pessoa ou instituição no evento em questão.
  Mas, caso não haja maior detalhamento, por exemplo com a inclusão do agente 
  num vocabulário controlado, é melhor omitir todo o bloco `actor_role`.

  Caso o agente conste em algum vocabulário controlado, tal como o Union List 
  of Artists' Names ([ULAN]) do Instituto Getty, preencher os campos
  `actor_role > name > type > "uri"` e `actor_role > name > refid` com a URI do 
  registro no vocabulário.

  O campo `actor_role > name > concept` aceita as categorias do [DublinCore] :

  * `personal` : um indivíduo ;
  * `family` : uma genealogia genética ou social de pessoas, no sentido amplo 
    (inclusive filhos adotivos, genros / noras, discípulos com vínculos 
    afetivos ou que herdam o estúdio ou outros bens do mestre, etc.) ;
  * `corporate` : uma instituição, empresa, escola ou outro grupo 
    socioeconômico que não constitua laços de caráter familiar.

  Esses campos serão convertidos automaticamente pelo programa nos tipos usados 
  pelo [LIDO] em <http://terminology.lido-schema.org/actor_type>.

  O vocabulário controlado para o bloco `role` deve usar as categorias do 
  [AAT] : <http://vocab.getty.edu/page/aat/300024980> e 
  <http://vocab.getty.edu/page/aat/300025825>.

  Os blocos `qualifier`, `extent` e `source` devem seguir as instruções já 
  indicadas para blocos semelhantes.

  Em todas as datas, apenas **o ano é obrigatório**.
  Usar os qualificadores listados em 
  <http://terminology.lido-schema.org/earliestDate_type> e
  <http://terminology.lido-schema.org/latestDate_type>, respectivamente para 
  `start_date` e `end_date`.

  Os blocos opcionais `periods` e `cultures` são previstos pelo [LIDO] para 
  registrar informações sobre o período histórico ou o contexto cultural nos 
  quais os `events` tiveram lugar, se for relevante.
  Usar, para tanto, os vocabulários controlados aplicáveis.

  O mesmo se aplica aos blocos opcionais `material_tech` e `measurements`,
  onde é possível cadastrar, respetivamente, informações sobre materiais e 
  técnicas usados no evento, e medidas aferidas no evento.

  É possível mencionar outro evento relacionado ao evento que está sendo 
  cadastrado, bem como objetos presentes durante o evento, usando os blocos 
  `related_event` e `thing_present`.

  :warning: Os blocos `periods`, `cultures`, `material_tech`, `measurements`, 
  `related_event` e `thing_present` são opcionais e, em quase todos os casos, 
  desnecessários para o propósito dos Documentários.
  Cadastre-os apenas se forem relevantes para o seu próprio projeto de 
  investigação, e se for o caso, é obrigatório seguir a estrutura de 
  cadastramento de vocabulários controlados, com os campos `type: "uri"` e 
  `refid`.

  :picture: O bloco `media` permite incluir uma imagem, vídeo ou miniatura de 
  página da Wikipédia na visualização da linha do tempo.

</details>

```yaml
events:
  - text:
      headline: ""
      text: ""
    href: ""
    type: ""
    actor_role:
      - display: ""
        name:
          concept: "personal"
          type: "uri"
          refid: ""
        role:
          type: "uri"
          refid: ""
        qualifier:
        extent:
        source:
    start_date:
      year : ""
      month: ""
      day  : ""
      display_date: ""
      type : ""
    end_date:
      year : ""
      month: ""
      day  : ""
      display_date: ""
      type: ""
    periods:
    cultures:
    material_tech:
    measurements:
    related_event:
    thing_present:
    media:
      href: ""
      caption: ""
      credit: ""
      alt: ""
```


#### Grupo 6 : relacionamentos (opcional)

##### Tema

<details>
  <summary>Como preencher o tema</summary>

  Recomenda-se articular o tema em três níveis :
  descrição, identificação e interpretação.

  1. DESCRIÇÃO se refere a elementos imediatamente reconhecíveis sem
     necessidade de conhecimento especializado : coluna(ta)s, arcadas,
     brasões, cunhais, ornamentos em geral.
  2. IDENTIFICAÇÃO se refere ao reconhecimento das particularidades
     arquitetônicas ou iconográficas dos elementos : p. ex. as colunas
     são da ordem toscana, a abóbada é de aresta, o brasão pertence a
     tal família...
  3. INTERPRETAÇÃO diz respeito ao significado iconológico, alegórico
     ou político dos elementos, incluindo questões de status e estilo.

  O campo `type` aceita um dos termos abaixo definidos pelo [VRA Core] :

  * `conceptTopic` : tema interpretativo (equivale ao LIDO 
    <http://terminology.lido-schema.org/lido00524>) ;
  * `descriptiveTopic` : tema descritivo (equivale ao LIDO 
    <http://terminology.lido-schema.org/lido00525>) ;
  * `iconographicTopic` : tema iconográfico (equivale ao LIDO 
    <http://terminology.lido-schema.org/lido00745>) ;
  * `otherTopic` : outros tipos de tema (equivale ao LIDO 
    <http://terminology.lido-schema.org/lido00136>).

  Apenas `type` e `concept` são obrigatórios.

</details>

```yaml
subject:
  - display: ""
    type: ""
    extent:
    concept:
      type: "uri"
      refid: ""
      display: ""
```

##### Relações

<details>
  <summary>:handshake: Conceito de relações entre objetos :</summary>

 As formas mais comuns de relação no nosso projeto são :

 - depicted in: A edificação é representada numa pintura ou desenho
   artístico;

 - documented by: Informações sobre a edificação estão publicadas numa
   referência bibliográfica, processo administrativo ou outro documento
   textual impresso, manuscrito ou eletrônico;

 - has plan / has floor plan / has section / has elevation / has rendering:
   Essas relações mostram a existência de desenhos técnicos da
   edificação, sejam eles históricos ou recentes, compilados de fontes
   externas a este projeto de pesquisa.

 - has construction drawing / has design / has sketch:
   Essas relações se referem a desenhos históricos (fontes primárias)
   que atestam o processo de projeto da edificação.

 ATENÇÃO : OS DESENHOS PRODUZIDOS POR ESTE PROJETO DE PESQUISA DEVEM SER 
 CADASTRADOS NO GRUPO `resource`, MAIS ABAIXO.

 O grupo `relation` é destinado unicamente a cadastrar relações desta
 edificação com objetos autônomos, tais como outras edificações,
 conjuntos urbanos, obras de artes visuais, referências
 bibliográficas ou acervos arquivísticos.

</details>

```yaml
relation:
  - display: ""
    type: "" # http://terminology.lido-schema.org/relatedWorkRelType
    # ATENÇÃO: A obra titular desta ficha é o SUJEITO da relação.
    # Portanto, se estamos citando uma pintura que retrata a edificação
    # objeto desta ficha, o tipo de relação será "Is Depicted In", na
    # voz passiva.
    display_object: "" # <lido:displayObject xml:lang="@lang">       {{{7
    # <lido:object>                                                 {{{7
    # Para objetos não cadastrados no nosso banco de dados,
    # usar preferencialmente um identificador universal como Wikidata.
    concept:
    # Preencher os grupos abaixo no caso de o objeto não estar
    # cadastrado nas nossas bases de dados.
    resource: # <lido:objectWebResource>
      - teaser: "" # Link para uma imagem de pré-visualização, se houver.
        alt: ""
        caption: ""
        credit: ""
        href: "" # Link para uma página externa que descreve o objeto
    object_type: # <lido:objectType> Formatar como o grupo <lido:objectWorkTypeWrap>
    name: # <lido:objectName> Formatar como o grupo <lido:titleSet>
    object_note: # <lido:objectNote>
      text: ""
      source: # Fonte para a descrição do objeto, se houver.
    # O grupo `source` serve para indicar fontes de informação SOBRE
    # este relacionamento. No caso de uma relação de referência
    # bibliográfica (is documented by), a referência deve ser cadastrada
    # como sendo o próprio objeto relacionado <lido:relatedWork>.
    source: # Formatar como os demais grupos `source`.
```


#### Grupo 7 : direitos (obrigatório)

<details>
  <summary>:lock_with_ink_pen: Como declarar os direitos incidentes :</summary>

  > :warning: Este bloco se refere a eventuais direitos autorais sobre A 
  > EDIFICAÇÃO E O SEU PROJETO, não sobre o conteúdo da ficha ou sobre a 
  > iconografia relacionada.

  Os direitos podem ser do tipo `generic` (padrão) ou `specific`.

  Por padrão, as casas tradicionais pertencem ao domínio público até prova em 
  contrário.
  Essa informação e a declaração de direitos NKC (Sem direito autoral 
  conhecido) NÃO PODE ser omitida da ficha.

  * Preencher `earliest_date` com a data de início da vigência dos direitos ou 
    a data do preenchimento da ficha.
  * `latest_date` pode ser omitido se não houver fim da vigência.
  * `holder` pode ser omitido se a obra estiver no domínio público.

</details>

```yaml
rights:
  - concept: "generic"
    type:
      type: "uri"
      refid: "https://rightsstatements.org/vocab/NKC/1.0/"
      display: "Sem direito autoral conhecido"
    temporal:
      earliest_date: # Formatar como outros grupos de data.
      latest_date:
    holder:
```

#### Grupo 8 : Coleções (não implementado)

Ainda não implementamos este grupo.


#### Grupo 9 : representações gráficas (obrigatório)

A FAZER: preencher o [[Tutorial para elaboração de desenhos]].


##### Identificação das representações gráficas

<details>
  <summary>
    :triangular_ruler: Como identificar os desenhos
  </summary>

  Cada representação gráfica da nossa edificação deve ser identificada e 
  descrita com precisão, usando os padrões internacionais de interoperabilidade 
  de documentação arquitetônica.

  `type:`
  : Usar um vocabulário controlado para identificar o tipo de representação,
    por exemplo as hierarquias do Getty AAT
    [obras visuais](http://vocab.getty.edu/hier/aat/300191086).
    ou [formatos de informação](http://vocab.getty.edu/hier/aat/300220751)

  `rel_type:`
  : Usamos os tipos de relação previstos pelo [VRA Core].
  Provavelmente necessitamos apenas de :
  
  - `planFor` : desenho técnico bidimensional de levantamento
    (padrão, pode ser omitido) ;
  - `modelFor` : modelo tridimensional, com ou sem informações construtivas 
    associadas (BIM) ;
  - `imageOf` : outras representações em duas dimensões da edificação ;
  - `preparatoryFor` : representação técnica de projeto para intervenções a 
    serem realizadas (ou já realizadas) na edificação.

  `description:`
  : Um título para a representação gráfica.
    Deve ser sucinto e descritivo, incluindo apenas as informações necessárias 
    para o distinguir de representações eventualmente semelhantes,
    por exemplo grau de precisão ou número da revisão.

  `perspective:`
  : Tipo de vista do desenho. Usar a numeração da ISO 19650--2 :

    - 0 = geral
    - 1 = planta baixa (padrão, pode ser omitido)
    - 2 = elevação
    - 3 = corte
    - 4 = mapa de elementos
    - 5 = detalhe
    - 6 = mapa de revestimentos
    - 7 = planta de forro
    - 8 = vista ou modelo 3D
    - 9 = definido pelo agente

  `unit:`
  : Unidade de medida usada no dimensionamento da representação,
    por exemplo metros ou milímetros (usar um vocabulário controlado).
    Se omitido, o padrão é milímetros.

  `date:`
  : Data de execução desta representação gráfica,
    pode ser um campo de data complexa.
    Incluir descrição textual em `display` somente se houver necessidade de
    mencionar alguma particularidade sobre o processo de produção deste
    desenho, diferenças com respeito a versões anteriores, etc.

  `source:`
  : Entidade que forneceu este desenho, por padrão é o nosso projeto.

  `citation:`
  : Fontes de informação usadas para a produção deste desenho.

  `credit:`
  : [ORCiD] da pessoa que executou esta representação gráfica.

  `rights:`
  : Direitos sobre esta representação, caso sejam diferentes dos direitos sobre
    a ficha da edificação.

</details>

```yaml
resource:
  - id:
      type: "uri"
      refid: ""
    type:
      type: "uri"
      refid: ""
      display: ""
    rel_type: "planFor"
    description: ""
    perspective: 1
    unit:
    date:
    source:
      - type: "corporate"
        name:
          type: "uri"
          refid: "https://tradicional.arq.br"
          display: "Documentário da arquitetura tradicional"
    citation:
    credit: ""
    rights:
```

##### Imagens e outros recursos fornecidos para as representações

<details>
  <summary>
    :framed_picture: Como identificar as imagens e demais recursos
  </summary>

  `representation:`
  : Os desenhos ou modelos da edificação são apresentados online por meio de
    imagens vetoriais ou bitmap.

    Cada desenho ou modelo pode ser apresentado sob várias representações, como
    pré-visualização, imagem original, ou serviço [IIIF].
    Essas imagens devem ser identificadas como segue :

    As categorias de representação previstas no [LIDO] podem ser consultadas
    em <http://terminology.lido-schema.org/resourceRepresentation_type>
    e são inseridas na ficha como um mapa contendo :

    `preview_image:`
    : uma única miniatura da imagem original ;

    `provided_image:`
    : uma lista de versões ampliadas ou originais da imagem,
      vetorial ou bitmap ;

    `provided_3d:`
    : um modelo tridimensional ou IFC da edificação ;

    `service:`
    : apenas no caso de a imagem ser fornecida como um serviço dinâmico
      online, tal como a especificação [IIIF] ;

    Obs.: não usamos a opção `placeholder`, ela será preenchida automaticamente 
    em caso de ausência da miniatura,
    nem outros tipos de miniaturas que não imagens.
    A especificação LIDO admite listar mais de uma miniatura,
    mas tampouco prevemos essa hipótese.

    No processamento da ficha, os nomes acima serão substituídos pela URI do 
    respetivo termo LIDO.

    Cada mapa acima por sua vez pede as seguintes informações :

    `format:`
    : Campo disciplinado pela especificação [DublinCore] no campo
      [format](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/format/).
      Esta especificação sugere a [lista de tipos de mídia IANA].

      No caso de haver mais de uma descrição de formato na lista acima,
      preferir as que começam com `image/`.

    `href:`
    : Obrigatoriamente uma URI.
    No caso de `preview_image` ou `provided_image`, o link deve referenciar
    diretamente o arquivo (ficheiro) da imagem.
    Em se tratando de `provided_3d` ou `service`, o link deve remeter a uma 
    página web que forneça a respetiva API ou as informações acerca do modelo.
    (A FAZER) Ver [Instruções para carregar imagens e desenhos].

    `caption:`
    : Legenda ou título da imagem, para apresentação na galeria do site.
    Se omitida, a descrição do recurso visual será utilizada no seu lugar.

    `alt:`
    : Texto alternativo para leitores de tela.

    `credit:`
    : [ORCiD] de quem forneceu a imagem, se for diferente de quem produziu a 
    representação gráfica original.
    Pode ser omitido.

    `measurements:`
    : Formatar como as medidas do grupo `format`, mas incluindo dimensões
      digitais em pixels e resolução.
      Caso seja relevante, incluir a escala do desenho :

      `scale:`
      : Número inverso da escala da imagem, se ela tiver uma resolução ou
        tamanho de página definidos.
        Por exemplo, para um desenho na escala 1 : 100, `scale: 100`.

</details>

```yaml
resource:
  - id:
    ...
    representation:
      preview_image:
        format: "image/jpeg"
        href: ""
      provided_image:
        - format: "image/vnd.dxf"
          href: ""
          caption: ""
          alt: ""
          credit: ""
          measurements:
            - ...
              scale: 1
```


##### Imagens para apresentação no site

Incluir uma imagem de cabeçalho e teaser (miniatura) se possível.
Pode ser uma imagem histórica, fotografia, etc., desde de permitida a sua 
reprodução nos sites dos Documentários.

```yaml
header:
  teaser: "https://i.pinimg.com/564x/f7/76/49/f7764902ee90d4fc48b6f795307bc366.jpg"
  overlay_image: "https://i.pinimg.com/originals/f7/76/49/f7764902ee90d4fc48b6f795307bc366.jpg"
  caption: ""
```


#### Fim dos metadados

```yaml
---

```

Fechar o bloco dos metadados com uma linha contendo apenas três hifens.


### Conteúdo textual

Deixe uma linha em branco após o fechamento dos metadados e inclua aqui
uma descrição morfológica e histórica da edificação com texto livre,
usando formatação Markdown.

Poderá incluir um segundo bloco de metadados para indicar as referências 
bibliográficas da descrição textual, no campo `nocite`.
O formato é uma lista de chaves de citação do Zotero
(cada uma começando com `@`) separadas por vírgulas.

```yaml
---
nocite: ""
---
```


## Observações complementares


[Casa dos Sete Candeeiros]: https://github.com/arqtrad/casa/blob/main/br-ba-salvador-casa_7_candeeiros.md?plain=1

[Programming Historian]: https://programminghistorian.org/pt/

[GitHub Desktop]: https://github.com/apps/desktop?locale=pt-br

[SmartGit]: https://www.smartgit.dev/

[Fórum de discussão]: https://github.com/orgs/arqtrad/discussions 

[*issue* no repositório da Casa]: https://github.com/arqtrad/casa/issues

[Zotero]: https://www.zotero.org/groups/2495935/arquitetura_tradicional_luso-brasileira/

[Global Building Atlas]: https://github.com/zhu-xlab/GlobalBuildingAtlas 

[QGIS]: https://qgis.org/

[ORCiD]: https://orcid.org/

[SIPA]: https://monumentos.gov.pt/

[HPIP]: https://hpip.org/

[iPatrimonio]: https://ipatrimonio.org/

[VRA Core]: https://www.loc.gov/standards/vracore/

[ULAN]: https://www.getty.edu/research/tools/vocabularies/ulan

[IIIF]: https://iiif.io/

[lista de tipos de mídia IANA]: https://www.iana.org/assignments/media-types
