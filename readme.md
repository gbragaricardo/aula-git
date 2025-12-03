## 1. Por que o Git é considerado um sistema de controle de versãodistribuído?

É distribuído porque cada desenvolvedor tem uma cópia completa do histórico do projeto em sua máquina local, e não apenas a versão mais recente, o que permite trabalhar e fazer commits offline.

## 2. Qual a diferença entre working directory, staging area e repository?

O working directory é a pasta de trabalho onde está o repositório local. A staging area é uma área temporária onde você seleciona e prepara as alterações que farão parte do próximo commit. O repository é onde o Git armazena o histórico e os commits permanentemente.


## 3. Para que serve o comando git clone ?

Serve para baixar uma cópia completa de um repositório remoto (como um projeto no GitHub) para a sua máquina local, incluindo todo o histórico de versões.


## 4. Onde estão implementados fisicamente working directory, staging areae repository ?

O working directory são os arquivos visíveis do seu projeto. A staging area e o repository estão implementados dentro da pasta oculta .git na raiz do projeto.


## 5. Quais os estados de um arquivo no repositório do git ?

Os estados principais são Untracked, Modified, Staged e Unmodified.


## 6. Explique as possíveis transições de estado de um arquivo no repositório do Git?

Um arquivo Untracked ou Modified é movido para o estado Staged (preparado) usando o comando git add. Um arquivo Staged é movido para o estado Unmodified (salvo) usando o comando git commit. Se você editar um arquivo Unmodified, ele volta para o estado Modified.

## Pergunta: Qual foi a mensagem exibida após o comando git init e o queela significa na prática?

Initialized empty Git repository in D:/dev/aula-git/.git/

## 1. Qual o estado do arquivo antes e depois do git add ?

Antes do add o estado era untracked, depois passou para tracked e staged.

## 2. O que significa o estado untracked e tracked ?

Untracked é um arquivo que está no repositório mas o git não está monitorando e versionando, tracked é quando o arquivo passa a ser versionado pelo git.

## 3. Qual o objetivo do git commit ?

O git commit confirma as alterações feitas no arquivos que estão sendo trackeados pelo git, e cria um "registro" do repositório naquele momento.

## 4. Qual o estado do arquivo após o git commit ?

O arquivo fica no estadp de unmodified


## 1. O que o comando git diff mostra?

Ele mostra as diferenças entre os arquivos no diretório de trabalho e a área de preparação, exibindo exatamente quais linhas foram alteradas mas que ainda não foram adicionadas com o comando git add.

## 2. Qual commit está atualmente apontado por HEAD?

O commit "dde5b0e Primeiro commit"


## 1. Como verificar em qual branch você está?

O comando git branch mostra quais branchs existem e qual está sendo utilizada no momento

## 2. O que acontece se você rodar git merge nova-feature estando na branch principal?

O Git vai pegar as alterações feitas na branch nova-feature e aplicár dentro da branch principal, unindo as duas e atualizando o código.

## 1. O que significa o -u no comando git push -u origin main ?

A flag -u faz o push das alterações locais da branch main para o repositório remoto chamado rastreado como origin, vinculando o para que o push do repositório local direcione para a branch remota origin/main nas próximas vezes.

## 2. Como verificar os remotes configurados no repositório?

Para ver os remotes configurados usa-se o comando git remote.

## 4. Encerramento e Discussão

## Qual etapa foi mais difícil?

Entender como o git relaciona o repositório local com um repositório online.

## Como o Git ajuda na colaboração?

O Git ajuda na colaboração permitindo que o time trabalhe em paralelo sem que um sobrescreva o código do outro e mantém um histórico de quem fez o quê

## Que diferença faz ter um repositório remoto?

O repositório remoto é importante porque ele funciona como um backup seguro do projeto e é o ponto central para onde todos enviam e de onde buscam o código mais atualizado.

