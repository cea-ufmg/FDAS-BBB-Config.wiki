Configurar login por SSH sem senha é muito útil na hora de copiar arquivos ou realizar testes que necessitam de múltiplos reboots. Para isso é possível gerar um par de chaves pública e privada usando o programa `ssh-keygen`.

No computador de desenvolvimento, execute o comando

```
ssh-keygen -t rsa
```

E gere uma chave salvando o arquivo em `~/.ssh/id_rsa` e sem senha. É possível gerar uma chave com outro nome, salvando em outro lugar, mas nesse caso é necessário fazer algumas configurações adicionais. Na pasta `.ssh` serão criados dois arquivos, `~/.ssh/id_rsa` e `~/.ssh/id_rsa.pub`. Copie a chave pública `id_rsa.pub` para o BeagleBone.

```
scp id_rsa.pub debian@192.168.7.1:~/
```

Em seguida, no BeagleBone, crie a pasta `~/.ssh` se ela não existir e adicione o conteúdo da chave pública no arquivo authorized keys. É importante também alterar as permissões dos arquivos para que eles não sejam modificados sem permissão, como medida de segurança.

```
mkdir ~/.ssh
chmod go-rwx ~/.ssh
cat id_rsa.pub >> ~/.ssh/autorized_keys
chmod go-rw ~/.ssh/autorized_keys
```

Pronto, agora é possível fazer login sem digitar a senha!

Criando um atalho para a conexão
--------------------------------

Além de fazer SSH sem senha, é possível criar um _alias_ para a conexão, de forma que não seja necessário digitar `debian@192.168.7.2` toda vez que for conectar ou transferir arquivos. Para configurar isso é só editar o arquivo `~/.ssh/config`. A minha configuração está abaixo.
 
```
Host fdas
    Hostname 192.168.7.2
    User debian
    IdentityFile ~/.ssh/id_rsa
```

Para conectar, é só executar o comando `ssh fdas`. Para copiar arquivos basta fazer `scp arquivo_local.txt fdas:~/`

