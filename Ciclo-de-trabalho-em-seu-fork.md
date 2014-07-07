## 1. Verifique sua cópia local
Em seu computador, vá para o diretório de sua cópia local do seu fork. Você deve estar no ramo principal (master), que deve estar sincronizado com sua cópia no GitHub. Para verificar use

`git status`

Se você receber a mensagem

`On branch master`

`Your branch is up-to-date with 'origin/master'`.

Está tudo atualizado, siga para o passo 2. Se a mensagem for diferente veja seção seguinte.

### Apenas se suas cópias não estão atualizadas
Se isso aconteceu logo de saída você não seguiu todo o ciclo de trabalho indicado aqui ...
Ok, acontece. Abaixo árvore de decisão e comandos para resolver:

* Há modificações não adicionadas para commit?
  * **NÃO** : vá para próximo passo
  * **SIM** : digite `git add *` e vá para o próximo passo
* Arquivos na cópia local sem commit?
  * **NÃO** : vá para próximo passo
  * **SIM** : Faça o commit com o comando `git commit -m "mensagem clara e informativa"`e siga para o próximo passo.
* Cópia remota desatualizada?
  * **NÃO** : O que você está fazendo aqui? Vá para a seção 2 , abaixo. 
  * **SIM** : Envie os commits locais para sua cópia remota do fork no GitHub com `git push origin master`.

## 2. Atualize sua cópia local em relação ao projeto principal

O repositório do projeto (https://github.com/piLaboratory/TWoLife) pode ter recebido modificações. Antes de começar seu trabalho, incorpore estas modificações.

Primeiro adicione para commit eventuais modificações que ocorreram no repositório do projeto original (de onde você fez seu fork): 

`git fetch upstream`

Se houve modificações, faaça o merge com a sua cópia local (pode pedir solução manual de conflitos):

`git merge upstream/master`

## 3. Faça modificações em seu fork

Trabalhe nos arquivos de sua cópia local. Ao terminar adicione as modificações para commit:

`git add *`

E então faça commit em sua cópia local (comentários informativos, por favor)

`git commit -m "comentário claro e informativo" `

## 4. Envie as modificações para sua cópia do fork no GitHub

`git push origin master`

Enquanto estiver trabalhando numa tarefa esta é a maneira de manter seu fork. Quando terminar a tarefa solicite um pull request para adicionar seu trabalho ao projeto principal.

## 5. Finalizou uma tarefa?
Hora de solicitar um merge com o projeto original. Veja [[aqui|pull-requests]].