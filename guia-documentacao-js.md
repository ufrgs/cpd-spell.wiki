# Documentação do código JavaScript

## Método 1
* Instale o [Documentation.js](http://documentation.js.org/)
* Dentro da pasta raiz do projeto, execute o comando ```documentation build ponto/js/ -f html -o ponto/docs/documentation```
* Acesse o endereço [localhost:8080/ponto/docs/documentation](localhost:8080/ponto/docs/documentation)

| Argumento	| Argumento extenso | Descrição	|
|:---|:---|:---|
|-f|--format|Formato da documantação (HTML, Markdown)|
|-o|--output|Pasta a ser armazenada a documentação|

## Método 2
* Instale o [JSDoc](http://usejsdoc.org/)
* Dentro da pasta raiz do projeto, execute o comando ```jsdoc ponto/js/ -d ponto/docs/jsdoc/```
* Acesse o endereço [localhost:8080/ponto/docs/jsdoc](localhost:8080/ponto/docs/jsdoc)

| Argumento	| Argumento extenso | Descrição	|
|:---|:---|:---|
|-d|--destination|Pasta a ser armazenada a documentação|
