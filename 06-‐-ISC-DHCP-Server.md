### O que é o ISC DHCP Server?

O ISC DHCP Server (Internet Systems Consortium Dynamic Host Configuration Protocol Server) é um software de código aberto que automatiza a atribuição de endereços IP e outras configurações de rede para dispositivos em uma rede. Com ele, os dispositivos clientes podem obter suas configurações de rede automaticamente ao se conectarem, eliminando a necessidade de configurar manualmente cada dispositivo.

### Tutorial: Configurando o ISC DHCP Server no Ubuntu Server 24.04

1. Desligue a máquina virtual.
2. Ative um segundo adaptador de rede na máquina virtual e configure-o no modo Rede Interna.
3. Reinicie a máquina virtual.

#### Passo 2: Configurando as Interfaces de Rede

Primeiro, acesse o terminal com permissões de superusuário.

```bash
sudo su
```

Verifique as interfaces de rede disponíveis.

```bash
ip a
```

Passo 3: Instalando o ISC DHCP Server

Instale o servidor DHCP ISC.

```
apt install isc-dhcp-server
```

Passo 4: Configurando o ISC DHCP Server

Edite o arquivo de configuração padrão do servidor DHCP.

```
nano /etc/default/isc-dhcp-server
```

Configure o arquivo com as seguintes linhas para definir a interface de rede usada pelo servidor DHCP:

DHCPDv4_CONF=/etc/dhcp/dhcpd.conf
INTERFACES="enp0s8"

Navegue até o diretório de configuração do DHCP.

```
cd /etc/dhcp
ls -la
```

Edite o arquivo de configuração principal do DHCP.

```
nano dhcpd.conf
```

Adicione a seguinte configuração ao arquivo para definir as opções de rede e as reservas de IP:

```
option domain-name "adrian.com";
option domain-name-servers 1.1.1.1, 9.9.9.9;

default-lease-time 86400;
max-lease-time 172800;

ddns-update-style none;

authoritative;

subnet 10.0.0.0 netmask 255.255.255.0 {
  range 10.0.0.100 10.0.0.200;
  option domain-name-servers 1.1.1.1, 9.9.9.9;
  option domain-name "adrian.com";
  # option subnet-mask 255.255.255.0;
  option routers 10.0.0.1;
  option broadcast-address 10.0.0.255;
  default-lease-time 86400;
  max-lease-time 172800;
}

host impressora {
  hardware ethernet 08:00:07:26:c0:a5;
  fixed-address 10.0.0.150;
}
```

Passo 5: Reiniciando e Verificando o Serviço DHCP

Reinicie o serviço ISC DHCP Server para aplicar as mudanças.

```
systemctl restart isc-dhcp-server
```

Verifique o status do serviço para garantir que está funcionando corretamente.

```
systemctl status isc-dhcp-server
```