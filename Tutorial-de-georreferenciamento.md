As fichas de edificações possuem dois tipos de localização : ponto e polígono.

Este tutorial incluirá informações sobre como localizar os dados geográficos 
das edificações, como cadastrar esses dados nas fichas e quais ferramentas 
temos para trabalhar com eles.

## Onde encontrar informações de georreferenciamento

Para as fichas de edificações dos Documentários da arquitetura tradicional,
devemos procurar informações de georreferenciamento nas seguintes, fontes,
NESTA ORDEM :

1. Cadastro do patrimônio cultural (SICG do Iphan no Brasil, SIPA em 
   Portugal) ;
2. Mapa digital do cadastro municipal, regional ou nacional, onde o polígono da 
   implantação da edificação possa ser extraído em formato vetorial e 
   georreferenciado segundo um sistema de coordenadas conhecido ;
3. Não havendo nenhum dos dois anteriores, recorrer ao Global Building Atlas.


## Como obter o Global Building Atlas

Segundo o [repositório oficial do projeto][GBA.LoD1]:

> O Global Building Atlas é um conjunto de dados fornecendo cobertura global e 
> completa de polígonos de edificações (GBA.Polygon), alturas (GBA.Height), e 
> modelos tridimensionais das edificações com nível de detalhe 1 (LoD1) 
> (GBA.LoD1).
>
> Trata-se do primeiro conjunto de dados abertos a oferecer dados em 2D e 3D de 
> alta qualidade, consistentes e completos sobre construções individuais em 
> escala global.

O repositório contém implantações (polígonos) e alturas (para extrudar os 
polígonos, caso desejado) de edificações geradas a partir de imagens de 
satélite.
Esses dados estão organizados em quadrículas com 5 graus de latitude e 
longitude cada uma.
Para usar esses dados, é preciso baixar o arquivo correspondente à quadrícula 
de que necessitamos.
Os arquivos/ficheiros em formato geoJSON estão na aba `Files and versions` do 
repositório [GBA.LoD1], conforme a captura de tela abaixo :




Em `representative/lod1.geojson` encontrará o mapa das quadrículas,
que pode ajudar a saber qual quadrícula necessita baixar.
Em `Polygon` estão os mapas 2D das edificações, organizados por continente.
Basta clicar na `:arrow_down:` para baixar o conjunto de dados :



Depois, deve carregar a camada vetorial correspondente no seu programa de 
Sistemas de Informação Geográfica.
Como os arquivos/ficheiros são muito pesados (alguns têm vários gigabytes), o 
processo será demorado.
As instruções a seguir são para o [QGIS], caso use outro programa deverá 
encontrar outro modo de chegar ao mesmo resultado.


## Preencher a locação

Esta seção mostra como obter as coordenadas do centro geométrico de uma 
edificação no QGIS.
Neste exemplo, usamos uma quadrícula do Global Building Atlas,
mas as instruções servem para qualquer camada vetorial.

:warning: IMPORTANTE : verifique sempre se a projeção da camada do Global 
Building Atlas está em EPSG:4326 (WGS84).
Caso contrário, as coordenadas podem ser geradas em metros UTM em vez de graus 
geográficos.


Use a função `Vector > Geometry Tools > Centroids` para gerar o ponto no centro 
geométrico da edificação.
Em seguida, selecione o ponto que terá sido gerado numa camada temporária,
e obtenha as suas coordenadas.
Um modo conveniente de fazer isso é com o plugin `GetWKT` :


Copie a latitude e a longitude para a ficha da edificação como segue :

```yaml
spatial:
  site:
    location:
      lat: -12.975915665500011
      lon: -38.511749804
      source:
        type: "corporate"
        name:
          refid: "https://huggingface.co/datasets/zhu-xlab/GBA.LoD1"
          display: "Global Building Atlas LoD1"
```

## Preencher a implantação

Com o polígono da edificação selecionado, use diretamente o plugin `GetWKT` na 
função `get JSON` para obter as coordenadas da implantação da edificação :



Copie a parte do resultado que inclui os colchetes `[[[...]]]` e cole na ficha 
da edificação como segue :

```yaml
spatial:
  site:
    display: "Ladeira da Praça, 8

    Salvador, Bahia, Brasil"
    name:
      refid: "https://lugar.tradicional.arq.br/32FHX+7H"
    location:
      lat: -12.975915665500011
      lon: -38.511749804
      source:
        type: "corporate"
        name:
          refid: "https://huggingface.co/datasets/zhu-xlab/GBA.LoD1"
          display: "Global Building Atlas LoD1"
    extent:
      type: "Polygon"
      coordinates: ""
      source:
        type: "corporate"
        name:
          refid: "https://huggingface.co/datasets/zhu-xlab/GBA.LoD1"
          display: "Global Building Atlas LoD1"
```


[GBA.LoD1]: https://huggingface.co/datasets/zhu-xlab/GBA.LoD1

[QGIS]: https://qgis.org
