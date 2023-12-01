# Guia de Desenvolvimento 

# 🍱 Conhecendo a estrutura do Projeto

> Legendas:
> 📜: script (SQL ou outros)
> 📔: documentação

* `📦 resources`: 
* `📦 lib`: contém bibliotecas JAR necessárias, se houver
* `📦 out`:
* `📁 backend`: estrutura do backend do projeto feito com Java puro
  * `📁 src/main/java/com/voleyrant`
     * `📁 DAO`: classes de Data Acess Object
     * `📁 model`: modelagem das classes
     * `📁 util`: 
       * `⚙️ ConnectionConfig.java`:
       * `📄 ConnectionFactory.java`
     * `📁 enumeracoes`: enumerações
     * `⭐ Main.java`: 
* `📁 frontend`: estrutura do frontend do projeto, disponível após a conlusão da parte 1 do projeto
   * `📁 src`
      * `📁 components`: Componentes React reutilizáveis.
      * `📁 pages`: Páginas React que representam diferentes visualizações.
      * `💅 styles`: Arquivos de estilo CSS.
      * `⭐ index.html`: Página HTML principal.
      * `⭐ main.js`: Arquivo de entrada principal para a aplicação React.
* `✏️ README.md`: 

# 🌳 Conhecendo as branches

## Branches principais
* `master-1`: contém todas as implementações da parte 1 da especificação do projeto;
* `master-2`: contém todas as implementações da parte 1 e 2, mas só será criada quando todas as funcionalidades da branch `main-1` tiverem sido atendidas;

## Branch de propósito específico
> Essas branches serão criadas com base na _issue_ que o desenvolvedor está atuando e que, após a sua finalização, irá ser comparada e mesclada a uma das branches principais.

* `feat/numero_da_issue`: referente a funcionalidade especificada em uma issue;
  * Exemplo: `feat/5`, `feate/11` e etc
  * Caso essa feat precise ser refeita: `feat/5-update-1`
* `docs/nome_documento`: utilizado para informar documentos que foram adicionados aos diretórios do projeto;
  Exemplo: `docs/diagrama-uml`
* env

# ✍️ Padrões de Commit

> Pode realizar mais de um commit em uma branch. 

É interessante que as mensagem de commit reflitam o que foi feito, seja em um conjunto de classes, classe específica, método ou outro componente do projeto (DAO, DTO, Service, Interface, Enumerações e etc).

Em resumo, os padrões de commit podem ser:

* Nome da Classe: Descrição
* Componente/Classe: Descrição
* [Categoria] Nome da Classe: Descrição

> Categoria pode ser: feat, feature, hotfix, update, refatoração e etc

# 🎯 Sobre as issues

As issues servem para descrever os requisitos de determinadas funcionalidades do projeto como também acompanhar o desenvolvimento do projeto como um todo através das Milestones e Labels.

![image](https://github.com/sammid37/BD/assets/23618006/04c2d9b3-67ec-4526-8184-696833c7d5ec)

## Labels

Servem para indicar o nível de prioridade de determinado conjunto de requisitos (baixa, média ou alta), status de desenvolvimento (to dev, developing, pull request e done) e outras características. 

## Milestones

Indica o progresso do projeto dentro de um marco.

## Comentários da Issue

Podem ser utilizadas para anexar evidências de desenvolvimento, dúvidas, sinalizar sobre o desenvolvimento de uma funcionalidade em um outra issue e etc. 


# 🍃 Como realizar Pull Request (PR)

Um Pull Request é uma proposta de alteração de código que você envia para um repositório de destino. Ele é utilizado quando você fez alterações em um branch específico do seu repositório (normalmente um branch de recurso ou uma ramificação de correção de bug) e deseja que essas alterações sejam incorporadas ao branch principal (ou qualquer outro branch alvo) do repositório.

1. Remova a label `Developing` da issue que está atuando para `Pull Request`;
2. Criar PR
  a. Anexar nos comentários do próprio PR o que foi feito, pode incluir uma descrição e/ou imagens;
  b. Marcar na issue backlog #1 ou #2 o que foi concluído
  c. Informar branch `base`(selecionar master-1 ou master-2 e a branch de `compare`, no caso, a branch com suas alterações)
  d. Adicionar Labels relevantes (se necessário) e Milestones (Parte 1 ou Parte 2)
  e. Adicionar revisor
  f. Finalizar e aguardar aprovação

  ![image](https://github.com/sammid37/BD/assets/23618006/3cf629e4-9bdd-4731-aad5-cb424b26be83)

3. Aprovar MR 

![image](https://github.com/sammid37/BD/assets/23618006/6883781b-ed9c-406f-846f-0ead4122469a)


# 🐱‍💻 Comandos úteis de Git

## Essencial

```bash
git pull # obtem últimas atualizações da branch que você está
git reset --hard # caso deseje resetar quaisquer alterações que tenha feito na branch, cuidado
git pull origin <nome_da_branch_alvo> # para caso a branch que você está esteja desatualizada com alguma branch principal
```

### Sobre conflitos

As vezes a nossa branch pode estar desatualizada com o conteúdo de alguma branch que desejamos trabalhar e quando tentamos puxar essas informações, podem ocorrer conflitos. Para trata conflitos, usamos o comando `git pull origin <branch_alvo>` e tratamos os conflitos via IDE.

## Relacionado a branches
```bash
git branch -a # lista todas as branches locais e remotas
git checkout <nome_da_branch> # navega para uma branch
git checkout -b <nome_da_branch> # cria e navega para a nova branch
```

## Adicionar arquivos via terminal

```bash 
git add * # adiciona todos os arquivos que sofreram alterações, não muito interessante
git add diretorio/* # adiciona todos os arquivos do diretório informado
git add diretorio/arq # adiciona arquivo espececífico de diretório
git add diretorio/arq diretorio/arq ... diretorio/arq # adiciona diversos arquivos dos diretórios informado
```

## Mensagem de commit via terminal
```bash
git commit -m 'mensagem do commit'
git log # exibe o histórico de commits
```

## Publicar alterações
> após adicionar arquivos e definir mensagem de commit

```bash
git push -u origin <nome_da_branch>
``` 