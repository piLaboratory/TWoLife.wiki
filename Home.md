# **T**he **W**alk **o**f **Life**

## Crie seu fork do projeto
### Ramo principal (Master)
### Documentação Doxygen

## Ciclo de trabalho
1. Em seu computador, vá para o diretório de sua cópia local do seu fork. Você deve estar no ramo principal (master), que deve estar sincronizado com sua cópia no GitHub. Para verificar use
> git status
Que deve retornar
> On branch master
> Your branch is up-to-date with 'origin/master'.
2. Se sua cópia local estiver desatualizada em relação à do GitHub faça um pull
> git pull
3. Se sua cópia local estiver avançada em relação à do GitHub siga os passos 6 a 8
4. Atualize seu fork com eventuais mudanças já adicionadas no site do projeto ():
> git fetch upstream
> # Fetches any new changes from the original repository
> git merge upstream/master
> # Merges any changes fetched into your working files
5. Trabalhe na sua cópia local. 
6. Ao terminar adicione as modificações para commit:
> git add .
7. Faça commit em sua cópia local (comentários informativos, por favor)
> git commit -m "comentário" 
8. Envie as mudanças para a cópia de seu fork no GitHub
> git push origin master