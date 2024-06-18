
O que é o BIND9?

O BIND9 (Berkeley Internet Name Domain) é um software de servidor de nomes de domínio (DNS) de código aberto amplamente utilizado. Ele oferece uma implementação robusta e confiável do protocolo DNS, permitindo a resolução de nomes de domínio em endereços IP e vice-versa em redes TCP/IP.
Tutorial: Instalando e Configurando o Servidor DNS com BIND no Ubuntu Server 24.04
Passo 1: Acessando o Terminal com Privilégios de Superusuário

Antes de iniciar a instalação, precisamos garantir que temos permissões de superusuário. Isso nos permite executar comandos administrativos.

```
sudo su
```

Passo 2: Instalando o BIND

O próximo passo é instalar o BIND (Berkeley Internet Name Domain), que é um software servidor DNS amplamente usado.

```
apt install bind9 bind9utils
```

Passo 3: Configurando a Rede com Netplan

Vamos configurar a rede para usar um endereço IP estático.


```
cd /etc/netplan
nano 50-cloud-init.yaml
```

Edite o arquivo 50-cloud-init.yaml para configurar um IP estático:

```
network:
  ethernets:
      enp0s3:
          dhcp4: no
          addresses:
            - 192.168.1.254/24
          routes:
            - to: default
              via: 192.168.1.1
          nameservers:
            addresses:
              - 192.168.1.254
  version: 2
```

Aplique as configurações de rede:

```
netplan apply
```

Verifique se o IP foi configurado corretamente:

```
ip a
```

Passo 4: Configurando o BIND

Vamos navegar até o diretório de configuração do BIND e editar os arquivos de configuração.

```
cd /etc/bind
ls -la
```

Passo 5: Editando named.conf.local

Vamos configurar as zonas DNS.

```
nano named.conf.local
```

Adicione as configurações para a zona direta e a zona reversa:

```
zone "thiago.com" {
type master;
file "/etc/bind/db.thiago.com";
};

zone "1.168.192.in-addr.arpa" {
type master;
file "/etc/bind/db.1.168.192.in-addr.arpa";
};
```

Passo 6: Editando named.conf.options

Vamos adicionar um servidor de encaminhamento DNS.

```
nano named.conf.options
```

Adicione a seguinte linha ao arquivo:

```
forwarders {
  1.1.1.1;
};
```

```
Passo 7: Criando os Arquivos de Zona

Vamos criar os arquivos de zona necessários.

Copie o arquivo de exemplo db.local para criar o arquivo de zona direta:

cp db.local db.thiago.com
nano db.thiago.com

Edite o arquivo db.thiago.com para configurar a zona direta:

$TTL    604800
@       IN      SOA     servidor.thiago.com. root.thiago.com. (
                              2         ; Serial
                        604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                        604800 )       ; Negative Cache TTL
;
@       IN      NS      servidor.thiago.com.
servidor        IN      A       192.168.1.254
www.    IN      A       192.168.1.254
```

Copie o arquivo de exemplo db.0 para criar o arquivo de zona reversa:

```
cp db.0 db.1.168.192.in-addr.arpa
nano db.1.168.192.in-addr.arpa
```

Edite o arquivo db.1.168.192.in-addr.arpa para configurar a zona reversa:

```
$TTL    604800
@       IN      SOA     servidor.thiago.com. root.thiago.com. (
                              1         ; Serial
                        604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                        604800 )       ; Negative Cache TTL
;
@       IN      NS      servidor.thiago.com.
254     IN      PTR     servidor.thiago.com.
254     IN      PTR     www
```

Passo 8: Configurando o Resolvedor DNS

Vamos configurar o arquivo resolv.conf para usar nosso novo servidor DNS.

```
nano /etc/resolv.conf
```

Adicione a seguinte linha:

```
nameserver 192.168.1.254
```

Vamos adicionar uma entrada ao arquivo hosts para nosso servidor DNS.

```
nano /etc/hosts
```

Adicione a seguinte linha:

```
192.168.1.254 www.thiago.com
```

Passo 10: Reiniciando o BIND

Após fazer todas as configurações, precisamos reiniciar o BIND para que as mudanças tenham efeito.

```
systemctl restart bind9
```

Verifique o status do BIND para garantir que está funcionando corretamente:

```
systemctl status bind9
```

Passo 11: Testando a Configuração

Vamos testar a configuração do DNS usando o nslookup.

```
nslookup servidor.thiago.com
```
