## 0. Cópias local e remota sincronizadas

Em seu computador, vá para o diretório de sua cópia local do seu fork. Você deve estar no ramo principal (**master**). O outro ramo é o **gh-pages**. Ambos devem estar sincronizados com a cópia de seu fork no GitHub. Verifique com os comandos

`git fetch origin`

e então 

`git checkout master`

Que deve responder:

`Already on 'master'`

`Your branch is up-to-date with 'origin/master'.`

Caso contrário, incorpore as modificações da cópia remota à sua cópia local do branch **master**:

`git merge origin/master`

E repita o mesmo para o branch **gh-pages**:

`git checkout gh-pages`

E se a mensagem indicar faça o merge com

`git merge origin/gh-pages`

## 1. Atualize sua cópia local em relação ao projeto principal

Ok, sua cópia de trabalho (fork) local está sincronizada com a cópia remota, em sua conta GitHub. Mas o repositório do projeto ( de onde você fez o fork, https://github.com/piLaboratory/TWoLife) pode ter recebido modificações que você ainda não incorporou à sua cópia local. Antes de começar seu trabalho, incorpore também estas modificações.

Primeiro adicione para commit eventuais modificações que ocorreram no repositório do projeto original: 

`git fetch upstream`

Agora vá para a cópia local de seu branch **master**

`git checkout master`

Faça o merge com a sua cópia local 

`git merge upstream/master`

Uma mensagem indicará se houve modificações. Se houver o merge tentará incorporá-las à sua cópia local. Em alguns casos o merge pode indicar solução manual de conflitos.

Agora faça o mesmo para a cópia local de seu branch **gh-pages**

`git checkout gh-pages`

`git merge upstream/gh-pages`

## 2. Verifique pendências em sua cópia local

Você pode ter commits pendentes do passo anterior, ou de modificações anteriores que você esqueceu de enviar. Para verificar use

`git checkout master`

Se você receber a mensagem

`Your branch is up-to-date with 'origin/master'`.

Está tudo atualizado, siga para o passo 3. Se a mensagem for diferente veja abaixo.

### Apenas se suas cópias não estão atualizadas

1. Há modificações não adicionadas para commit?
  1. **NÃO** : vá para próximo passo
  2. **SIM** : digite `git add *`. Agora você tem arquivos sem commit. Vá para 2.ii.
2. Arquivos na cópia local sem commit?
  1. **NÃO** : vá para próximo passo
  2. **SIM** : Faça o commit com o comando `git commit -m "mensagem clara e informativa"` . Agora sua cópia remota precisa ser atualizada com estes commits. Vá para 3.ii
3. Cópia remota desatualizada?
  1. **NÃO** : O que você está fazendo aqui? Vá para a seção 3 , abaixo. 
  2. **SIM** : Envie os commits locais para sua cópia remota do fork no GitHub com `git push origin master`.

Agora verifique mesmo para a cópia local do branch **gh-pages**

`git checkout gh-pages`

e repita os procedimentos acima.

## 3. Um branch para cada tarefa
Tenha um branch local para cada tarefa. Para criá-lo use:

`git branch nomedatarefa`

E para ir para o branch da tarefa use

`git checkout nomedatarefa`

Se este branch não estiver atualizado em relação ao master local atualize-o

`git merge master`

## 4. Faça modificações em seu branch local

Ufa! Agora o que interessa. Trabalhe nos arquivos de sua cópia local. Ao terminar adicione as modificações para commit:

`git add *`

E então faça commit em seu branch local (comentários informativos, por favor)

`git commit -m "comentário claro e informativo" `

Enquanto estiver trabalhando numa tarefa esta é a maneira de manter sua cópia local. 

## 5. Terminou a tarefa? 
### 5.1. Faça merge com o master local
Em seguida faça merge deste branch ao branch master local

`git checkout master`

`git merge nomedatarefa`

Depois deste merge você pode apagar seu branch da tarefa.

### 5.2. Envie as modificações para sua cópia do fork no GitHub

`git push origin master`

## 6. Gere a documentação Doxygen
Instruções [[aqui|Documentação-Doxygen#2-atualização-da-documentação-doxyfile-toda-vez-que-alterar-documentação]].

## 7. Proponha o merge de seu fork com o fork do projeto
Depois que tudo está funcionando perfeitamente em sua cópia local e você já atualizou a cópia remota é Hora de solicitar um merge com o projeto original. Veja [[aqui|pull-requests]].