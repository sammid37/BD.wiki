# Primeiros passos

```bash
# clone o repositório, caso seja a primeira vez
git clone https://github.com/sammid37/BD.git

# crie uma branch para trabalhar em uma issue
git checkout -b feature/num # pode ser fix ou feature a depender da especificação da issue
```

Lembre-se que ao finalizar o seu trabalho, realize o commit via terminal ou IDE. 

Feito isso, abra um Pull Request para incluir suas alterações na `master-1`.

## Continuando o trabalho

Conforme vão surgindo novas necessidades, o projeto vai crescendo. Com isso, surge a necessidade de estar com a branch principal atualizada!

```bash
# vá para a branch principal
git checkout master-1 

# atualize o conteúdo
git pull

# vá para uma nova branch de trabalho
git checkout -b feature/num
```

Caso haja conflitos entre versões do código...

Em breve.

# Executando o programa 

```bash
# compile todos os arquivos java
javac *.java

# execute a classe main
java -cp "C:\Users\saman\OneDrive\Documentos\UFPB\BD\;C:\Users\saman\OneDrive\Documentos\UFPB\BD\resources\mysql-connector-j-8.2.0.jar" Main
```