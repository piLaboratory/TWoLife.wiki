O Doxygen usa comentários padronizados no código para gerar um hipertexto de documentação. A documentação Doxygen de nosso projeto está no branch [**gh-pages**](https://github.com/piLaboratory/TWoLife/tree/gh-pages). Para cada projeto o GitHub permite criar um brach destes para abrigar um site (detalhes [aqui](https://help.github.com/articles/user-organization-and-project-pages)). 

A cada vez que o código ou comentários sofrem mudanças que afetem a documentação é preciso atualizar o branch **gh-pages**. Siga as instruções para fazer isso:

## 1. Preparação dos diretórios (basta uma vez)
* No seu computador, vá para o diretório da cópia e trabalho de seu fork do projeto. Cerifique-se de que está no branch **master** digitando:

`git checkout master`

* Crie um diretório chamado **html** no branch **master**
* Certifique-se que há no branch master um arquivo `.gitignore` que tenha uma linha

`html/`

* Certifique-se de que no branch **master** há o arquivo de configuração `Doxyfile`, com os parâmetros

`OUTPUT_DIRECTORY       = doc`
`HTML_OUTPUT            = html`

* 
* Adicione e dê commit para estas modificações

`git add *`
`git commit -m "setup no master para documentacao doxygen"`