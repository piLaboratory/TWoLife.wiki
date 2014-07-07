## 1. Verifique sua cópia local
Em seu computador, vá para o diretório de sua cópia local do seu fork. Você deve estar no ramo principal (master), que deve estar sincronizado com sua cópia no GitHub. Para verificar use

`git status`

Que deve retornar

`On branch master`

`Your branch is up-to-date with 'origin/master'`.

### Cópia local desatualizada
Se sua cópia local está desatualizada em relação á remota você não seguiu todo o ciclo de trabalho ...

Ok, acontece. Se há arquivos não indicados para commit indique-os com

`git pull`

Se todos os arquivos estão indicados mas falta fazer commit faça com:

`git commit -m "mensagem clara e informativa" `

E por fim se está tudo indicado e com commit envie para sua cópia remota do fork no GitHub com

`git push origin master`


## 2. Atualize sua cópia local em relação ao projeto principal
O ([repositório do projeto](https://github.com/piLaboratory/TWoLife)) pode ter recebido modificações. Antes de começar seu trabalho, incorpore estas modificações.

Primeiro adicione para commit eventuais modificações que ocorreram no repositório do projeto original (de onde você fez seu fork): 

`git fetch upstream`

Se houve modificações, faaça o merge com a sua cópia local (pode pedir solução manual de conflitos):

`git merge upstream/master`

## Faça modificações em seu fork

Trabalhe nos arquivos de sua cópia local. Ao terminar adicione as modificações para commit:

`git add *`

E então faça commit em sua cópia local (comentários informativos, por favor)

`git commit -m "comentário" `

## Envie as modificações para sua cópia do fork no GitHub

`git push origin master`

Enquanto estiver trabalhando numa tarefa esta é a maneira de manter seu fork. Quando terminar a tarefa solicite um pull request para adicionar seu trabalho ao projeto princpal.

## Finalizou uma tarefa?
Hora de solicitar um merge com o projeto original. Veja aqui.