## Ciclo de trabalho

### Verifique sua cópia local
Em seu computador, vá para o diretório de sua cópia local do seu fork. Você deve estar no ramo principal (master), que deve estar sincronizado com sua cópia no GitHub. Para verificar use

`git status`

Que deve retornar

`On branch master`

`Your branch is up-to-date with 'origin/master'`.

Se sua cópia local estiver desatualizada em relação à do GitHub faça um pull

`git pull`

Se sua cópia local estiver avançada em relação à do GitHub siga os passos das seções  [[Envie as modificações ..|Envie as modificações para sua cópia do fork no GitHub]]

### Atualize sua cópia local em relação ao projeto principal

Atualize seu fork com eventuais mudanças já adicionadas no site do projeto (https://github.com/piLaboratory/TWoLife). Primeiro adicione para commit eventuais modificações que ocorreram no repositório do projeto original (de onde você fez seu fork): 

`git fetch upstream`

E então faça o merge das eventuais modificações (pode pedir solução manual de conflitos)

`git merge upstream/master`

### Faça modificações em seu fork

Trabalhe nos arquivos de sua cópia local. Ao terminar adicione as modificações para commit:

`git add *`

E então faça commit em sua cópia local (comentários informativos, por favor)

`git commit -m "comentário" `

### Envie as modificações para sua cópia do fork no GitHub

`git push origin master`

Enquanto estiver trabalhando numa tarefa esta é a maneira de manter seu fork. Quando terminar a tarefa solicite um pull request para adicionar seu trabalho ao projeto princpal.

### Finalizou uma tarefa?
Hora de solicitar um merge com o projeto original. Veja aqui.