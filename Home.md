### Guia de Instalação de um Servidor com Ubuntu Server 24.04 usando VirtualBox

#### Introdução

Seja bem-vindo ao nosso guia detalhado sobre como configurar serviços essenciais no Ubuntu Server 24.04! Neste passo a passo, você aprenderá a instalar e configurar seis serviços fundamentais que transformarão seu servidor em uma poderosa ferramenta de rede. Abordaremos os seguintes tópicos:

- **Apache**: Um dos servidores web mais utilizados e confiáveis, ideal para hospedar sites e aplicações web.
- **ProFTPD**: Um servidor FTP seguro e flexível, excelente para transferência de arquivos.
- **BIND9**: O principal software de DNS (Domain Name System), responsável por resolver nomes de domínio em endereços IP.
- **Samba**: Software de código aberto que facilita o compartilhamento de arquivos e impressoras entre sistemas Linux e Windows.
- **ISC DHCP Server**: Um servidor DHCP que gerencia a alocação de endereços IP na rede, simplificando a administração.
- **Squid**: Um proxy de cache eficiente que otimiza o uso da largura de banda da internet e controla o acesso a recursos da web.

#### Pré-requisitos

Antes de iniciar a configuração da máquina virtual para instalar o Ubuntu Server 24.04, é essencial garantir que você cumpra os seguintes pré-requisitos:

##### Requisitos do Sistema

- **Processador**: Pelo menos 1 GHz ou superior.
- **Memória RAM**: Mínimo de 1 GB.
- **Espaço em Disco**: Pelo menos 5 GB de espaço livre.
- **Mídia de Instalação**: Porta USB ou drive de DVD para a mídia de instalação.

##### Software Necessário

- **VirtualBox**: Certifique-se de que o VirtualBox está instalado em seu sistema. Você pode baixá-lo do site oficial.

##### Imagem ISO do Ubuntu Server

- **Ubuntu Server 24.04 ISO**: Baixe a imagem ISO do Ubuntu Server 24.04 a partir do site oficial do Ubuntu.

#### Configurações Recomendadas da Máquina Virtual

Para garantir que a instalação do Ubuntu Server 24.04 ocorra sem problemas, recomenda-se configurar a máquina virtual com as seguintes especificações:

- **Nome**: "Ubuntu Server 24.04"
- **Tipo**: Linux
- **Versão**: Ubuntu (64-bit)
- **Memória RAM**: 2048 MB (2 GB) para um desempenho mais fluido.
- **Tamanho do Disco**: 10 GB (dinamicamente alocado).
- **Adaptadores de Rede**: Um adaptador em modo Rede Interna e um adaptador em modo Bridge.

Seguindo este guia, você estará pronto para instalar e configurar um servidor Ubuntu Server 24.04 robusto e eficiente, com todos os serviços essenciais necessários para uma rede bem administrada.