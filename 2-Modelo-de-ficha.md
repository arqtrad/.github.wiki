
## Orientações gerais

Todas as fichas dos projetos dos Documentários da arquitetura tradicional são 
arquivos de texto sem formatação, que podem ser criados e editados em programas 
como o Notepad++, Sublime Text, ou Zettlr, entre muitos outros.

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


### Metadados

```yaml
---
```

<details>
  <summary>Abertura</summary>

O bloco de metadados começa com uma linha contendo apenas três hifens,
sem nenhuma linha em branco no início do arquivo.
Não deixe linhas em branco *dentro* do bloco de metadados.

</details>

#### Bloco 1 : identificação

```yaml
title: ""
title_type: "descriptive" # Opcional, `descriptive` por padrão.
title_source:   # Opcional
  - refid: ""   # Código de citação usado na biblioteca do projeto no Zotero.
    note: ""    # (Opcional) Complemento à citação, por exemplo número de página.
    display: "" # Apenas se for preciso descrever a fonte de modo diverso
                # da referência bibliográfica gerada a partir do Zotero.
```

<details>
  <summary>Título preferencial</summary>

Um objeto é obrigatoriamente conhecido por um nome preferencial : `title`.
Se a edificação não tiver nome próprio, usar como título o endereço
na forma "Casa à rua Tal, 111".

O campo `title_type` pode ter um dos valores seguintes,
definidos pelo DublinCore.
O tipo padrão é `descriptive`, e pode ser omitido neste caso :

- brandName
- cited
- creator
- descriptive
- former
- inscribed
- owner
- popular
- repository
- translated
- other

A fonte do título `title_source` é opcional ;
um título pode ser atestado em mais de uma fonte.
Se a fonte for cadastrada, ela deve conter a chave de citação (`citation key`) 
que consta do registro bibliográfico na biblioteca do nosso projeto de pesquisa 
no [Zotero].

Todos os campos `source` no restante da ficha devem ser preenchidos do mesmo 
modo. (Equivalente DublinCore: `bibliographiCitation`)

</details>

```yaml
titles:
  - type:       # Opcional, mesma lista de opções que `title_type`.
    display: "" # Obrigatório: conteúdo do título alternativo.
    source:     # Opcional, formatar como `title_source`.
```

O bloco `titles` permite cadastrar outros nomes pelos quais a edificação será 
eventualmente conhecida.
É uma lista opcional de itens, e se existir, os campos de cada item da lista 
devem ser preenchidos como os do título principal.

Cada edificação terá um identificador gerado a partir do seu 
georreferenciamento usando Open Location Code ("PlusCode").
Este identificador usa o campo `id` (não incluído no modelo abaixo),
que será gerado automaticamente pelo programa WASTH.
Não é necessário cadastrar o `id` manualmente na ficha.

[Zotero]: https://www.zotero.org/groups/2495935/arquitetura_tradicional_luso-brasileira/


#### Bloco 2 : tipologia

```yaml
work_type:
  condition:      # Equivalente SICG: estado de preservação
    - type: "uri" # Tipo de referência: 'uri' (padrão), 'iri' ou 'local'
      display: "" # Descrição textual opcional.
      refid: ""   # Endereço de um termo de vocabulário controlado.
                  # O endereço deve ser um URI, IRI, ou código local,
                  # conforme selecionado em `type` acima.
      source:     # Uma referência que valida a informação fornecida neste bloco.
  form:           # Tipologia formal e espacial.
  function:       # Tipo de propósito, distinto de `use` abaixo.
  context:        # Situação de implantação, por exemplo urbano ou rural.
  material_tech:  # Caracterização construtiva geral.
  subject_type:   # Caracterização iconográfica.
  use:            # Uso do solo ou atividade(s) atual(is), distinto de `function`.
```

O grupo `work_type` é definido pela especificação [LIDO] como a categorização 
básica do objeto, a ser preenchida usando o nosso vocabulário controlado.
Há sete tipos na terminologia [object workType_type].

[object workType_type]: http://terminology.lido-schema.org/objectWorkType_type

Deve incluir, em geral, um item para cada um dos sete tipos
(mas é possível, e às vezes necessário, cadastrar mais de um item).

A estrutura de cada item está exemplificada sob o tipo `condition`.
O campo `source` deve ser formatado como já explicado para `title_source`.

> Obs.: Ainda não implementamos o bloco `objectClassification` do LIDO.
> Talvez ele não seja relevante para o documentário de arquitetura doméstica.


#### Bloco 3 : localização

Este bloco corresponde à terminologia do [DublinCore] `coverage > spatial`.

Ele inclui informações de georreferenciamento, nomes históricos de lugares e 
repositórios ou conjuntos aos quais pertence a edificação (por exemplo, um 
conjunto urbano tombado / classificado).

As informações de localização, especialmente o georreferenciamento,
são indispensáveis para espacializar todos os demais atributos da ficha.


##### Georreferenciamento

```yaml
spatial:
# <lido:repositoryWrap>                                             {{{4
# <lido:repositorySet lido:type="http://terminology.lido-schema.org/lido01018">
  - type: "site"                                                  # {{{5
  # Tipos de localização possíveis:
  #   site       == http://terminology.lido-schema.org/lido01018
  #   formerSite == http://terminology.lido-schema.org/lido01020
  #   intended   == http://terminology.lido-schema.org/lido01190
  #   other (usado para informar perímetros tombados e outros agrupamentos)
  # <lido:displayRepository xml:lang="@lang">                       {{{6
  # O nome da localização é opcional, mas recomendado para cadastrar
  # o endereço postal ou outra identificação nomeável do local.
    display: ""
  # </lido:displayRepository>
  # <lido:repositoryName>                                           {{{6
    repository: # Instituição que tombou o bem, por exemplo.
      type: "corporate" # personal, corporate, family, other
      term:
        type: "uri"
        refid: "" # Referência ao repositório numa API ou vocabulário.
  # </lido:repositoryName>
  # <lido:repositoryLocation>                                       {{{6
    # <lido:placeID lido:type="http://terminology.lido-schema.org/lido00099"> {{{7
    TODO: A nomenclatura do lugar agora depende do vocabulário controlado.
          "term" substitui as referências a cidade, estado, país.
    term: "" # URI referenciada no vocabulário controlado.
    # </lido:placeID>
    # <lido:namePlaceSet>                                           {{{7
    # <lido:gml>
    extent:                                                       # {{{7
      # A implantação da edificação pode ser composta por mais de um polígono.
      # <gml:Polygon><gml:pos>
      - type: "Polygon" # gml:Point, gml:LineString, gml:Polygon
        coordinates: ""
        # Como obter as coordenadas em formato JSON:
        # 1. Selecionar o polígono da edificação seguindo os passos 1 a 3 nas linhas 26 a 30, acima.
        # 2. Rodar o comando Plugin > Lat Lon Tools > Geometry to WKT/JSON
        # 3. Selecionar "Selected features only", "Output format type" = JSON
        # 4. Copiar o valor do campo "coordinates", incluindo os colchetes,
        #    e colar na linha acima.
        # O campo "srsName" não é usado no LIDO mas pertence ao GML.
        # Substituir o padrão pela projeção da planta cadastral municipal
        # ou do levantamento georreferenciado, caso sejam usados.
        srsName:
          type: "uri"
          refid: "https://www.opengis.net/def/crs/EPSG/0/4326"
          display: "EPSG4328:WGS84"
        # Identificar a fonte de autoridade da implantação
        # (não previsto no LIDO).
        # TODO: rightsSource
        source: # Mesmos campos que "repository", acima.
          type: "corporate"
          term:
            type: "uri"
            refid: "https://github.com/zhu-xlab/GlobalBuildingAtlas"
            display: "GlobalBuildingAtlas"
      # </gml:pos></gml:Polygon>
    # </lido:gml>
#     </lido:repositoryLocation>
#   </lido:repositorySet>
#   Opcional: incluir localizações com o tipo "other" (no LIDO,
#   "current repository") para se referir à inclusão do objeto em
#   conjuntos tombados, classificados ou inventariados, por exemplo.
#   <lido:repositorySet lido:type="http://terminology.lido-schema.org/lido01017">
    location:                                                     # {{{7
      # Latitude e longitude devem ser derivadas do centróide do
      # polígono definido acima, ou então de uma fonte de autoridade
      # como o SICG (Brasil) ou o SIPA (Portugal).
      # Inscrever os valores sem aspas e com ponto decimal.
      # <gml:Point><gml:pos>
      type: "gml:Point" # Não alterar.
      lat:
      lon:
      alt: # Em metros acima do nível do mar. Não usado no LIDO.
      srsName: # Como no grupo "extent"
      source: # Como no grupo "extent"
      # </gml:pos></gml:Point>
#   </lido:repositorySet>
#   <lido:repositorySet>
```

DCMI coverage:spatial (continua <lido:objectIdentificationWrap>)  {{{3
NOTA DE CONCEITO : no LIDO, a espacialização do objeto é propriedade
subordinada à coleção museológica. Por isso, a localização geográfica
de bens imóveis fica atrelada a uma concepção institucional de
repositório.


##### Nomes históricos de lugares

```yaml
locationHistoric:                                                 # {{{5
# O campo `locationHistoric` se refere a designações alternativas
# ou jursidições antigas para o mesmo local, NÃO à localização
# original de uma construção fisicamente deslocada (para tanto,
# cadastrar outra localização do tipo "formerSite").
# Preencher apenas caso a nomenclatura seja relevante, por
# exemplo para nomear as antigas províncias de Portugal ou
# o Oeste da Bahia, que originalmente pertencia a Pernambuco,
# ou ainda se for relevante informar uma região física.
# TODO: este campo deixou de fazer parte de `spatial`.
#   <appellationValue lido:pref="http://terminology.lido-schema.org/lido00170" xml:lang="pt">
  - type: "corporate" # DublinCore: corporate, geographic, personal, other
    term:
      type: "uri"
      refid: "" # Link para o termo no vocabulário controlado
      display: "" # Opcional
#   </lido:repositorySet>
# </lido:namePlaceSet>
# </lido:repositoryWrap>
# -------------------------------------------------------------------- #
# (Continuação de <lido:objectIdentificationWrap>)                  {{{3
# </lido:objectIdentificationWrap>
date: # Data da última atualização da ficha no nosso repositório no formato ISO 8601 (AAAA-MM-DD). # lido:recordInfoSet > lido:recordMetadataDate
author: "" # Quem incluiu a ficha no repositório e preencheu esta ficha. Não confundir com o campo `creator` abaixo.
# </lido:descriptiveMetadata>
########################################################################
########################################################################
##                         CAMPOS OPCIONAIS                      {{{1 ##
########################################################################
########################################################################
#             Omitir as linhas ou os blocos não preenchidos            #
########################################################################
#                          Bloco 1 : Cadastro                     {{{2 #
########################################################################
# <lido:objectPublishedID lido:type="@type">                        {{{3
#   <!--
#      -Outros cadastros existentes no SICG ou no SIPA, catálogos,
#      -inventários, manifesto IIIF, Wikidata, etc.
#      -lido:type --- http://terminology.lido-schema.org/identifier_type
#      -
#      -Na exportação, o tipo deve ser automaticamente configurado como
#      -URI: http://terminology.lido-schema.org/lido00099
#      -se o campo `href` existir, caso contrário será considerado
#      -Local Identifier: http://terminology.lido-schema.org/lido00100
#      -
#      -Quando existir uma URI, o campo `source` é opcional, mas o campo
#      -`text` não é permitido.
#      -->
identifiers:
  - term:
      type: "uri"
      display: "" # Se esta linha existir, `type` será local.
      refid: "" # No formato repositoryID/objectID
    source: # Formatar como os demais grupos source.
# </lido:objectPublishedID>
# -------------------------------------------------------------------- #
########################################################################
#                         Bloco 2 : Descrição                     {{{2 #
########################################################################
# <lido:descriptiveMetadata xml:lang="pt">
# <!--
#    -Na exportação, haverá um único bloco <lido:descriptiveMetadata>
#    -compreendendo os campos obrigatórios e os opcionais.
#    -->
# <lido:objectIdentificationWrap>                                   {{{3
# <lido:titleWrap>                                                  {{{4
# Um objeto pode ser conhecido por mais de um nome.
# A lista opcional abaixo permite cadastrar títulos alternativos,
# obsoletos ou traduzidos/transliterados.
titles:
# <lido:titleSet lido:type="">
# Os tipos de título estão listados na hierarquia do Getty:
# http://vocab.getty.edu/page/aat/300417193
# Equivalentes DCMI: brandName, cited, creator, descriptive, former, inscribed, owner, popular, repository, translated, other
  - type: ""
    text: "" # <lido:appellationValue lido:pref="http://terminology.lido-schema.org/lido00170" xml:lang="pt">
    pref: "" # http://terminology.lido-schema.org/pref
#   <lido:sourceAppellation>
    # A fonte do título é opcional ; um título pode ser atestado em mais
    # de uma fonte. Equivalente DCMI: bibliographiCitation
    source: # Formatar como os outros grupos source.
#   </lido:sourceAppellation>
# </lido:titleSet>
# </lido:titleWrap>
# -------------------------------------------------------------------- #
# <lido:inscriptionsWrap>                                           {{{4
# Marcas, símbolos ou textos gravados na edificação, especialmente
# aqueles referentes à estrutura como um todo e não específicos a
# alguma de suas partes. Não usar para iconografia.
inscriptions:
# <lido:inscriptions lido:type="@type">
# Os tipos de inscrições podem seguir a hierarquia VRA Core:
# signature, mark, caption, date, text, translation, other
  - type: ""
    transcription: # <lido:inscriptionTranscription xml:lang="@lang">
      - lang: ""
        text: ""
# A descrição da inscrição informa local, dimensões e características.
# Os tipos de descrição podem ser extraídos da hierarquia Getty:
# http://vocab.getty.edu/page/aat/300220469
    description:   # <lido:inscriptionDescription type="@type">
                   # <lido:descriptiveNoteID>[index]</lido:descriptiveNoteID>
      - text: ""
        source: # <lido:sourceDescriptiveNote>
# </lido:inscriptions>
# </lido:inscriptionsWrap>
# -------------------------------------------------------------------- #
# DCMI format (continua <lido:objectIdentificationWrap>)            {{{3
format:
# <lido:objectMeasurementsWrap>                                     {{{4
  extent:
    # <lido:displayObjectMeasurements>                              {{{5
    display: ""
    # </lido:displayObjectMeasurements>
    # <lido:objectMeasurementsSet>                                  {{{5
    measurements:
      # Repetir para quantas medidas sejam relevantes.
        # <lido:measurementType>
        # http://terminology.lido-schema.org/objectMeasurementsSet_type
        # ATENÇÃO! A caracterização do tipo de medidas difere com
        # respeito aos demais grupos: ela tem uma <tag> própria em vez
        # de um atributo lido:type na tag principal.
      - type: "http://terminology.lido-schema.org/lido00927"
        # </lido:measurementType>
        value:     # <lido:measurementValue>
        # TODO: formatar campos skos:Concept como workType, etc.
        unit: # Usar vocabulário controlado <lido:measurementUnit><skos:Concept>
        extent: "" # <lido:extentMeasurements><skos:Concept [Objects Facet]>
        # <lido:qualifierMeasurements>
        # Vocabulário controlado : http://vocab.getty.edu/page/aat/300435720
        qualifier: ""
        # </lido:qualifierMeasurements>
        format: # <lido:formatMeasurements><skos:Concept>
        shape:  # <lido:shapeMeasurements><skos:Concept>
        scale:  # <lido:scaleMeasurements><skos:Concept>
        source: # Opcional
#   </lido:objectMeasurementsSet>
# </lido:objectMeasurementsWrap>
# -------------------------------------------------------------------- #
# <lido:objectMaterialsTechWrap> (DCMI: format:medium)              {{{4
# Usar discernimento para 
# Identificar sistemas, materiais e técnicas que interessam ao
# conhecimento da edificação no seu conjunto.
  # <lido:objectMaterialsTechSet>
  medium:
    # <lido:displayMaterialsTech>                                   {{{5
    display: ""
    # </lido:displayMaterialsTech>
    # <lido:materialsTech type="http://terminology.lido-schema.org/lido00132"> {{{5
    material:
      - type: "support" # medium, support, other
      # Repetir quantas vezes necessário.
      # <lido:termMaterialsTech><skos:Concept>
      # Usar vocabulário controlado em :
      # http://vocab.getty.edu/page/aat/300010358
        term:
      # </lido:termMaterialsTech>
        extent:  # <lido:extentMaterialsTech> Formatar como <lido:extentMeasurements>.
        source:  # <lido:sourceMaterialsTech> Formatar como os demais grupos `source`.
    # </lido:materialsTech>
    # <lido:materialsTech type="http://terminology.lido-schema.org/lido00131"> {{{5
    technique: # Estrutura idêntica à de `material`
#     </lido:materialsTech>
#   </lido:objectMaterialsTechSet>
# </lido:objectMaterialsTechWrap>
# -------------------------------------------------------------------- #
# /DCMI format
# </lido:objectIdentificationWrap>
# -------------------------------------------------------------------- #
# <lido:eventWrap> (DCMI coverage:temporal)                        {{{3
########################################################################
# Linha do tempo. Instruções de formatação:                            #
# https://timeline.knightlab.com/docs/json-format.html                 #
# As categorias abaixo referenciam recursos externos a este site,      #
# em geral.                                                            #
########################################################################
# TODO: compatibilizar formato KnightLab com LIDO.
# O LIDO prevê um único campo de texto, mas o TimelineJS divide em
# `headline` e `text`.
# Além disso, `display_date` faz parte do campo <lido:displayEvent>.
events:
# <lido:eventSet lido:sortorder="n">                                {{{4
  # <lido:displayEvent xml:lang="@lang">                            {{{5
  - text:
      headline: ""
  # <lido:eventDescriptionSet>                                      {{{6
      text: ""
  # </lido:eventDescriptionSet>
  # </lido:displayEvent>
    # Os campos abaixo não são usados pelo TimelineJS.
    sortorder: # 1-n
# <lido:event>                                                      {{{5
    # O campo ID (`href`) é opcional e diz respeito, principalmente, a
    # eventos famosos que estejam cadastrados numa base como o Wikidata.
    href: "" # <lido:eventID>Wikidata</lido:eventID>
  #   <lido:eventType><skos:Concept>                                {{{6
  #   Equivalentes DCMI:
  #   alteration, broadcast, bulk, commission, creation, design,
  #   destruction, discovery, exhibition, inclusive, performance,
  #   publication, restoration, view, other
    type: "" # http://terminology.lido-schema.org/eventType
  #  </lido:eventType>
  #  <lido:roleInEvent> ??????????????????
  #  <lido:eventActor>                                              {{{6
    actor_role:
      # <lido:displayActorInRole>                                   {{{7
      - display: ""
            text: ""
      # </lido:displayActorInRole>
    # <lido:actorInRole>                                            {{{7
      # <lido:actor lido:type="@type">                              {{{8
      # Lista de tipos na hierarquia:
      # http://terminology.lido-schema.org/actor_type
      # Equivalentes DCMI: personal, corporate, family, other
        type: "personal"
      # <lido:actorID lido:type="http://terminology.lido-schema.org/lido00099">
      # se a linha `href` existir, lido:type será URI. Usar Wikidata.
        href: ""
      # </lido:actorID>
      # <lido:nameActorSet>
        name:
          - lang: "pt"
            text: "" # <lido:appellationValue xml:lang="@lang">
            source: # Fonte para a identidade do agente, não para a
                    # sua atuação no evento. Na maioria dos casos,
                    # será excesso de preciosismo preencher este campo.
        # </lido:nameActorSet>
        # </lido:actor>
        # <lido:roleActor>                                          {{{8
        role:
        # Usar termos das hierarquias:
        # ocupações: http://vocab.getty.edu/page/aat/300024980
        # atividade: http://vocab.getty.edu/page/aat/300025825
          href: "" # <skos:Concept rdf:about="href">
        # </lido:roleActor>
        # <lido:attributionQualifierActor>                          {{{8
        # Usar termos da hierarquia: http://vocab.getty.edu/page/aat/300404264
        qualifier:   # Omitir o grupo em caso de certeza.
          - href: "" # Mais de uma categoria de atribuição pode ser usada.
        # </lido:attributionQualifierActor>
        # <lido:extentActor>                                        {{{8
        extent: # Quando a ação se refere a parte(s) da edificação.
          - href: ""
        # </lido:extentActor>                                       {{{8
        source: # <lido:sourceActorInRole>
    # </lido:actorInRole>
  # </lido:eventActor>
    # Os campos acima não são usados pelo TimelineJS.
  # <lido:eventDate>                                                {{{6
  # <lido:displayDate xml:lang="@lang">                             {{{7
    # TODO: Gerar automaticamente usando uma combinação de
    # start_date > display_date e end_date > display_date
    # </lido:displayDate>
    # <lido:earliestDate lido:type="@type">concat(year, '-', month, '-', day) {{{7
    start_date:
      year : "" # Apenas o ano é obrigatório.
      month: ""
      day  : ""
      display_date: ""
      type : "" # http://terminology.lido-schema.org/earliestDate_type
    # </lido:earliestDate>
    # <lido:latestDate lido:type="@type">concat(year, '-', month, '-', day) {{{7
    end_date:
      year : "" # Apenas o ano é obrigatório.
      month: ""
      day  : ""
      display_date: ""
      type: "" # http://terminology.lido-schema.org/latestDate_type
    # </lido:latestDate>
  # </lido:eventDate>
  # <lido:periodName type="@type">                                  {{{6
    periods: # <skos:Concept rdf:about="@href">
      - type: "uri"
        concept: "" # http://terminology.lido-schema.org/periodName_type
        refid: ""
        display: ""
  # </lido:periodName>
  # <lido:culture type="@type">                                     {{{6
    cultures: # <skos:Concept rdf:about="@href"> Mesma estrutura que períodos.
  # </lido:culture>
  # <lido:eventPlace lido:type="@type">                             {{{6
  # O grupo eventPlace menciona outros lugares relacionados a um evento
  # atinente ao objeto desta ficha. A probabilidade de ser usado é baixa,
  # e diz respeito a casos de deslocação do objeto ou de envio de um
  # projeto elaborado em outro local.
  # </lido:eventPlace>
  # <lido:eventMethod>                                              {{{6
  # Funções desempenhadas para consecução do evento:
  # mudança de propriedade, tombamento (classificação), investigação,
  # análise, etc.
  #   <skos:Concept>
  # </lido:eventMethod>
  # <lido:eventMaterialsTech>                                       {{{6
  # Materiais e técnicas usados no evento.
  # Mesmas instruções que <lido:objectMaterialsTech>,
  # provavelmente associado aos tipos de eventos da hierarquia:
  # http://terminology.lido-schema.org/lido01154
  # </lido:eventMaterialsTech>
  # <lido:eventObjectMeasurements>                                  {{{6
  # Aferição de medidas durante o evento. Não é usado para designar
  # diretamente alterações físicas à edificação, mas para registrar
  # quando ocorreu um levantamento (por exemplo).
  # </lido:eventObjectMeasurements>
  # <lido:relatedEvent>                                             {{{6
  # Registro de um evento não diretamente incidente sobre o objeto, mas
  # relacionado com o evento aqui registrado.
  # </lido:relatedEvent>
  # <lido:thingPresent>                                             {{{6
  # Menciona coisas presentes no evento.
  # </lido:thingPresent>
  # O grupo `media` não é usado pelo LIDO, apenas pelo TimelineJS.  {{{6
    media:        # Uma mídia por evento, opcional:
      href: "" # pode ser uma prévia da Wikipédia, imagem ou vídeo.
      caption: "" # Legenda.
      credit: "" # Créditos, se houver.
      alt: "" # Descrição sucinta da mídia para acessibilidade.
# </lido:event>
# </lido:eventSet>
# </lido:eventWrap>
# -------------------------------------------------------------------- #
# <lido:objectRelationWrap>                                         {{{3
# <lido:subjectWrap> (DCMI coverage:subject)                        {{{4
########################################################################
# Recomenda-se articular o tema em três níveis :
# descrição, identificação e interpretação.
# 1. DESCRIÇÃO se refere a elementos imediatamente reconhecíveis sem
#    necessidade de conhecimento especializado : coluna(ta)s, arcadas,
#    brasões, cunhais, ornamentos em geral.
# 2. IDENTIFICAÇÃO se refere ao reconhecimento das particularidades
#    arquitetônicas ou iconográficas dos elementos : p. ex. as colunas
#    são da ordem toscana, a abóbada é de aresta, o brasão pertence a
#    tal família...
# 3. INTERPRETAÇÃO diz respeito ao significado iconológico, alegórico
#    ou político dos elementos, incluindo questões de status e estilo.
########################################################################
subject:
# <lido:subjectSet>                                                 {{{5
  # Repetir tantas vezes quanto necessário.
  - display: "" # <lido:displaySubject xml:lang="@lang">            {{{6
    # <lido:subject lido:type="@type">                              {{{6
    # Para o tipo de tema, seguir o vocabulário controlado em:
    # http://terminology.lido-schema.org/subject_type
    # Equivalentes VRA Core:
    # conceptTopic, descriptiveTopic, iconographicTopic, otherTopic
    type: "descriptiveTopic"
    extent: # Opcional <lido:extentSubject><skos:Concept [Objects Facet]>
    # Usar vocabulário controlado para apresentar o tema em termos de
    # descrição, identificação ou interpretação:
    concept: # <lido:subjectConcept><skos:Concept>
      type: "uri"
      refid: ""
      display: "" # Opcional
#   </lido:subject>
# </lido:subjectSet>
# </lido:subjectWrap>
# -------------------------------------------------------------------- #
# <lido:relatedWorksWrap> (DCMI relation)                           {{{4
########################################################################
# As formas mais comuns de relação no nosso projeto são :
#
# - depicted in: A edificação é representada numa pintura ou desenho
#   artístico;
#
# - documented by: Informações sobre a edificação estão publicadas numa
#   referência bibliográfica, processo administrativo ou outro documento
#   textual impresso, manuscrito ou eletrônico;
#
# - has plan / has floor plan / has section / has elevation / has rendering:
#   Essas relações mostram a existência de desenhos técnicos da
#   edificação, sejam eles históricos ou recentes, compilados de fontes
#   externas a este projeto de pesquisa.
#
# - has construction drawing / has design / has sketch:
#   Essas relações se referem a desenhos históricos (fontes primárias)
#   que atestam o processo de projeto da edificação.
#
########################################################################
# ATENÇÃO : OS DESENHOS PRODUZIDOS POR ESTE PROJETO DE PESQUISA DEVEM  #
#           SER CADASTRADOS NO GRUPO `RESOURCE`, MAIS ABAIXO.          #
# O grupo `relation` é destinado unicamente a cadastrar relações desta #
# edificação com objetos autônomos, tais como outras edificações,      #
# conjuntos urbanos, obras de artes visuais, referências               #
# bibliográficas ou acervos arquivísticos.                             #
########################################################################
relation:
  # <lido:relatedWorksSet lido:sortorder="@sortorder">              {{{5
  - display: "" # <lido:displayRelatedWork xml:lang="@lang">        {{{6
  # <lido:relatedWorkRelType><skos:Concept>                         {{{6
    type: "" # http://terminology.lido-schema.org/relatedWorkRelType
    # ATENÇÃO: A obra titular desta ficha é o SUJEITO da relação.
    # Portanto, se estamos citando uma pintura que retrata a edificação
    # objeto desta ficha, o tipo de relação será "Is Depicted In", na
    # voz passiva.
  # </lido:relatedWorkRelType>
  # <lido:relatedWork>                                              {{{6
    display_object: "" # <lido:displayObject xml:lang="@lang">       {{{7
    # <lido:object>                                                 {{{7
    # Para objetos não cadastrados no nosso banco de dados,
    # usar preferencialmente um identificador universal como Wikidata.
    term: # <lido:objectID> Formatar como o grupo <lido:objectPublishedID>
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
    # </lido:object>
  # </lido:relatedWork>
  # <lido:sourceRelatedWorkSet>                                     {{{6
    # O grupo `source` serve para indicar fontes de informação SOBRE
    # este relacionamento. No caso de uma relação de referência
    # bibliográfica (is documented by), a referência deve ser cadastrada
    # como sendo o próprio objeto relacionado <lido:relatedWork>.
    source: # Formatar como os demais grupos `source`.
  # </lido:sourceRelatedWorkSet>
# </lido:descriptiveMetadata>                                       {{{2
# -------------------------------------------------------------------- #
########################################################################
#                       Bloco 3 : Administrativo                  {{{2 #
########################################################################
# <lido:administrativeMetadata xml:lang="@lang">
# <lido:rightsWorkWrap>                                             {{{3
# Direitos
rights:
  - concept: "generic" # Generic or specific: 
    http://terminology.lido-schema.org/rightsType_type
    type:
      type: "uri"
      refid: "https://rightsstatements.org/vocab/NKC/1.0/"
      display: "Sem direito autoral conhecido" # <lido:creditLine>
    temporal: # <lido:rightsDate>
      earliest_date: # Formatar como outros grupos de data.
      latest_date:
    holder: # Formatar como `legalBody` mesmo em se tratando de uma
            # pessoa física.
# </lido:rightsWorkWrap>
# -------------------------------------------------------------------- #
# <lido:collection>                                                 {{{3
# TODO: Ainda não implementamos este grupo.
# </lido:collection>
# -------------------------------------------------------------------- #
# <lido:resourceWrap>                                               {{{3
resource:
  # <lido:resourceSet lido:sortorder="@sort">                       {{{4
  - sort: # [1-n] Ordem de apresentação dos itens.
    id: # <lido:resourceID>
      type: "uri"
      refid: ""
    # <lido:resourceRepresentation lido:type="@type">               {{{5
    # Cada recurso pode ser apresentado sob várias representações, como
    # pré-visualização, ampliação, ou serviço IIIF.
    representation:
      # http://terminology.lido-schema.org/resourceRepresentation_type
      - type: "placeholder" # http://terminology.lido-schema.org/resourceRepresentation_type
        teaser: "" # Link para uma miniatura, se houver
        format: "" # https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/format/
        href: "" # Link para o arquivo ou a página que contém a sua representação.
        measurements: # Um grupo de lista para cada medida (largura, altura, etc.)
          - type: "http://terminology.lido-schema.org/lido00927"
            unit:
              type: "uri"
              refid: "https://vocab.getty.edu/aat/300266190" # pixels
            value: # Dimensão numérica, sem unidade nem aspas.
            scale: # Representação numérica da escala, ou seja, se a escala for
                   # 1:100, registrar 0.01, por exemplo.
    # </lido:resourceRepresentation>
    # <lido:resourceType><skos:Concept rdt:about="@type">           {{{5
    # Trata-se do suporte (no caso, digital) e não do teor do desenho (planta, corte, etc.).
    # Provisoriamente incluir LoD neste campo.
    type: "Desenho técnico LoD100"
    # </lido:resourceType>
    # <lido:resourceDescription xml:lang="@lang">                   {{{5
    # Metadados arquitetônicos
    # Incluir extent, revision, suitability (B1192), LoD, period/date 
    # (representados, não do desenho).
    description: ""
    # </lido:resourceDescription>
    # <lido:resourcePerspective>                                    {{{5
    # Tipo de vista do desenho.
    # 0 = geral, 1 = planta baixa (padrão), 2 = elevação, 3 = corte, 4 = mapa 
    # de elementos, 5 = detalhe, 6 = mapa de revestimentos, 7 = planta de 
    # forro, 8 = vista ou modelo 3D, 9 = definido pelo agente
    perspective: 1
    # </lido:resourcePerspective>
    # <lido:resourceDateTaken>                                      {{{5
    date: # Data da versão atual deste desenho.
      # Incluir descrição textual em `display` somente se houver necessidade de
      # mencionar alguma particularidade sobre o processo de produção deste
      # desenho, diferenças com respeito a versões anteriores, etc.
      display: "" # <lido:displayDate>text</lido:displayDate>
      # <lido:date>
      earliest_date:
      latest_date:
      # </lido:date>
    # </lido:resourceDateTaken>
    # <lido:resourceSource>                                         {{{5
    source: # Fontes de informação usadas na produção deste desenho.
    credit: # Pessoa(s) responsável(is) pelo desenho e outros papéis.
            # Formatar como `legal_body`.
    # </lido:resourceSource>
    # <lido:rightsResource>                                         {{{5
    rights: # Formatar como os outros grupos `rights`.
    # </lido:rightsResource>
# </lido:relatedWorksSet>
# </lido:relatedWorksWrap>
# </lido:objectRelationWrap>
# </lido:resourceWrap>
# </lido:administrativeMetadata>
# -------------------------------------------------------------------- #
header:
  # Incluir uma imagem de cabeçalho e teaser (miniatura) se possível:
  teaser: "https://i.pinimg.com/564x/f7/76/49/f7764902ee90d4fc48b6f795307bc366.jpg"
  overlay_image: "https://i.pinimg.com/originals/f7/76/49/f7764902ee90d4fc48b6f795307bc366.jpg"
  caption: "" # Legenda e créditos da imagem.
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
