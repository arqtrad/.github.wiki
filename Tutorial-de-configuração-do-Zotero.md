Este manual explica como configurar a sua instalação do Zotero para inserir 
referências bibliográficas nas fichas do documentário.

## 1 Instalação do Zotero

Siga as instruções no site <https://www.zotero.org/support/installation> para o 
seu sistema operacional.
Se o seu sistema operacional for MacOS e tiver instalado o gerenciador de 
pacotes Homebrew, também pode instalar o Zotero usando :

```
brew install --cask zotero
```


## 2 Instalação do plugin Better BibTeX

Para gerar e usar as chaves de citação, precisará instalar no Zotero o plugin 
Better BibTeX.
Siga as instruções no site 
<https://retorque.re/zotero-better-bibtex/installation/index.html>.


## 3 Configuração das chaves de citação

Após instalar o plugin Better BibTeX, importe o arquivo com as configurações 
padrão disponível neste repositório : 
<https://github.com/arqtrad/zotero-better-bibtex-preferences>.

Para importar as preferências, dentro do Zotero acessar `Edit > Settings` (no 
MacOS, `Zotero > Preferences`), aba `Better BibTeX`, rolar até o final da 
janela e clicar em `Import Better BibTeX preferences/citation keys`.

A ordem de prioridade ao gerar chaves de citação é a seguinte :

1. Se tiver DOI, usar DOI ;
2. Se for um livro monográfico, usar ISBN ;
3. Se o livro monográfico tiver mais de um volume, acrescentar "\_v" seguido do 
   número do volume, ao final ;
4. :warning: Se for um capítulo de livro, **acrescentar manualmente** "\_" seguido 
   do número do capítulo, ao final (o plugin não permite fazer isso de modo 
   automático) ;
5. Se nenhum dos casos anteriores se aplicar, usar a fórmula : sobrenome do 
   autor (exceto partícula), ":", ano, primeira palavra do título (exceto 
   artigo), por exemplo : `lynch:1960image` para o livro *The Image of the 
   City* por Kevin Lynch, publicado em 1960.

