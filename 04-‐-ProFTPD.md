
## O que é o ProFTPD?

O ProFTPD é um servidor FTP de código aberto amplamente utilizado para transferência de arquivos em redes TCP/IP. Como um dos servidores FTP mais populares disponíveis, o ProFTPD oferece uma plataforma estável e confiável para transferência de arquivos entre clientes e servidores em ambientes Linux e Unix-like.
Tutorial: Instalando e Configurando o Servidor FTP com ProFTPD no Ubuntu Server 24.04
Passo 1: Acessando o Terminal com Privilégios de Superusuário

Antes de iniciar a instalação, precisamos garantir que temos permissões de superusuário. Isso nos permite executar comandos administrativos.

```
sudo su
```

Passo 2: Instalando o ProFTPD

O próximo passo é instalar o ProFTPD, que é um servidor FTP amplamente usado e conhecido por sua segurança e flexibilidade.

```
apt install proftpd
```

Passo 3: Navegando até o Diretório de Configuração do ProFTPD

Vamos para o diretório onde estão os arquivos de configuração do ProFTPD.

```
cd /etc/proftpd
```

Passo 4: Listando os Arquivos no Diretório

Vamos listar os arquivos e diretórios presentes em /etc/proftpd para entender sua estrutura.

```
ls -la
```

```markdown
Vamos modificar o arquivo de configuração principal do ProFTPD, `proftpd.conf`.

```bash
nano proftpd.conf
```

Dentro deste arquivo, faremos algumas configurações básicas:

```plaintext
ServerName "Nome do Servidor"

ShowSymlinks off

DefaultRoot ~

RequireValidShell off

MaxInstances 5

<Anonymous ~ftp>
  User ftp
  Group nogroup
  # Permit login using "anonymous" or "ftp"
  UserAlias anonymous ftp
  # Display all files as owned by ftp user
  DirFakeUser on ftp
  DirFakeGroup on ftp
  # Limit the maximum number of anonymous logins
  MaxClients 10

  # Display 'welcome.msg' at login and '.message' in each directory
  DisplayLogin welcome.msg
  DisplayChdir .message

  # Restrict WRITE operations in the anonymous root
  <Directory *>
    <Limit WRITE>
      DenyAll
    </Limit>
  </Directory>

  # Uncomment if you want to allow uploads to the 'incoming' directory
  # <Directory incoming>
  #   Umask 022  022
  #   <Limit READ WRITE>
  #     DenyAll
  #   </Limit>
  #   <Limit STOR>
  #     AllowAll
  #   </Limit>
  # </Directory>
</Anonymous>

TransferRate RETR 8:10

RootLogin off
```

Estas configurações realizam as seguintes ações:

- `ServerName "Nome do Servidor"`: Define o nome do servidor FTP.
- `ShowSymlinks off`: Desativa a exibição de links simbólicos.
- `DefaultRoot ~`: Restringe os usuários aos seus próprios diretórios.
- `RequireValidShell off`: Permite que usuários sem shell válido façam login.
- `MaxInstances 5`: Limita o número de usuários simultâneos.
- `<Anonymous ~ftp>`: Configura o acesso anônimo com várias subconfigurações:
  - `User ftp` e `Group nogroup`: Define o usuário e grupo para acessos anônimos.
  - `UserAlias anonymous ftp`: Permite login com "anonymous" e "ftp".
  - `DirFakeUser on ftp` e `DirFakeGroup on ftp`: Todos os arquivos parecem pertencer ao usuário e grupo ftp.
  - `MaxClients 10`: Limita o número máximo de logins anônimos simultâneos.
  - `DisplayLogin welcome.msg` e `DisplayChdir .message`: Mostra mensagens específicas ao login e mudança de diretório.
  - `<Directory *>` e `<Limit WRITE>`: Impede operações de escrita em diretórios anônimos.
- `TransferRate RETR 8:10`: Limita a taxa de download.
- `RootLogin off`: Desabilita login de root.

### Passo 6: Criando um Usuário FTP

Vamos criar um novo usuário FTP.

```bash
sudo adduser usuarioftp1
```

```markdown
Após criar o usuário FTP, precisamos ajustar suas permissões para garantir a segurança e o funcionamento adequado.

```bash
chown -R usuarioftp1:usuarioftp1 /home/usuarioftp1
chmod -R 755 /home/usuarioftp1
```

### Passo 8: Reiniciando o ProFTPD

Depois de realizar todas as configurações, é necessário reiniciar o serviço ProFTPD para que as mudanças tenham efeito.

```bash
systemctl restart proftpd
```

### Passo 9: Verificando o Status do ProFTPD

Vamos verificar se o ProFTPD está funcionando corretamente.

```bash
systemctl status proftpd
```

### Passo 10: Testando a Configuração do Servidor FTP

Finalmente, vamos testar a configuração do servidor FTP utilizando um cliente FTP. Podemos usar o comando `ftp` no terminal ou um cliente FTP gráfico.

```bash
ftp localhost
```

Tente fazer login com o novo usuário `usuarioftp1` para garantir que tudo esteja funcionando conforme o esperado.
