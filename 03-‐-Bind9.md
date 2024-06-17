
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