Nesta seção, exploraremos como criar uma máquina virtual utilizando o VirtualBox e instalar o Ubuntu Server 24.04. Através da virtualização, é possível simular um sistema operacional completo dentro do seu sistema principal, permitindo testes e configurações sem comprometer o sistema anfitrião.

### Criação da Máquina Virtual

**Passo 1: Iniciando o VirtualBox**
1. Abra o VirtualBox para visualizar a interface principal do programa, onde suas máquinas virtuais são gerenciadas.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/01.png)

**Passo 2: Criando uma Nova Máquina Virtual**
1. **Clique em "Novo"**: Na interface principal, clique no botão "Novo" para começar a criação de uma nova máquina virtual.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/02.png)

2. **Nomear a Máquina Virtual**:
   - **Nome**: Escolha um nome para a máquina virtual, por exemplo, "Ubuntu Server 24.04".
   - **Imagem ISO**: Selecione a ISO do Ubuntu Server 24.04.
   - **Pular Instalação Desassistida**: Marque esta opção e clique em "Próximo".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/03.png)

3. **Configurar Memória (RAM)**:
   - **Memória Base**: Defina a quantidade de RAM, por exemplo, 2048 MB (2 GB). Não utilize toda a memória do sistema anfitrião.
   - **Processadores**: Defina o número de CPUs, por exemplo, 2. Não utilize todos os CPUs do sistema anfitrião. Clique em "Próximo".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/04.png)

4. **Criar um Disco Rígido Virtual**:
   - Selecione "Criar um novo disco rígido virtual agora".
   - Defina o tamanho do disco virtual, por exemplo, 10 GB. Clique em "Próximo".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/05.png)

5. **Sumário**:
   - Confirme todas as configurações da máquina virtual e clique em "Próximo".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/create-vm/05.png)

**Passo 3: Configurando a Máquina Virtual**
1. **Selecionar a Máquina Virtual**:
   - Na interface principal do VirtualBox, selecione a máquina virtual recém-criada e clique em "Configurações".
2. **Configurar a Rede**:
   - Vá para a seção "Rede".
   - Para o "Adaptador 1", mude de "NAT" para "Bridge" (Adaptador em Ponte).

### Instalação do Ubuntu Server 24.04

**Passo 1: Iniciar a Máquina Virtual**
1. Abra o VirtualBox, selecione a máquina virtual e clique em "Iniciar".

**Passo 2: Iniciar a Instalação do Ubuntu Server 24.04**
1. **Escolha a Opção de Instalação**:
   - Selecione "Try or Install Ubuntu Server" e pressione "Enter".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/01.png)

2. **Selecione o Idioma**:
   - Escolha o idioma desejado para a instalação e pressione "Enter".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/02.png)

3. **Configurar o Teclado**:
   - Escolha a configuração de teclado apropriada ou aceite a padrão e clique em "Done".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/03.png)

4. **Selecione a Opção de Instalação**:
   - Escolha a opção desejada e clique em "Done".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/04.png)

5. **Configurar Rede**:
   - O instalador tentará configurar a rede automaticamente. Se necessário, ajuste as configurações. Na maioria dos casos, as configurações automáticas são adequadas.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/05.png)

6. **Configurar Proxy (opcional)**:
   - Se você utiliza um proxy para acessar a internet, configure-o aqui. Caso contrário, deixe em branco e clique em "Done".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/06.png)

7. **Configurar Mirror do Arquivo Ubuntu**:
   - Aceite o mirror padrão, a menos que precise de uma configuração específica.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/07.png)

8. **Configurar Particionamento de Disco**:
   - Escolha a opção de particionamento desejada. Para a maioria dos usuários, "Use An Entire Disk" é adequada. Selecione o disco virtual criado e clique em "Done".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/08.png)

9. **Configurar Perfil do Usuário**:
   - Digite seu nome, nome de usuário e senha. Estas informações serão usadas para criar a conta de administrador.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/09.png)

10. **Atualizar para Ubuntu Pro**:
    - Marque a opção "Skip Ubuntu Pro setup for now" e clique em "Done".

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/10.png)

11. **Configurar SSH (opcional)**:
    - Selecione se deseja instalar o OpenSSH server para permitir conexões SSH ao servidor. Recomenda-se selecionar esta opção para administração remota.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/11.png)

12. **Instalar Pacotes Adicionais (opcional)**:
    - Selecione pacotes adicionais que deseja instalar. Para um servidor básico, você pode pular esta etapa.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/12.png)

13. **Iniciar a Instalação**:
    - O instalador começará a copiar os arquivos e instalar o sistema. Este processo pode levar alguns minutos.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/13.png)

**Passo 3: Concluir a Instalação**
1. **Finalizar a Instalação**:
   - Após a instalação ser concluída, você será solicitado a reiniciar o sistema. Pressione "Enter" para reiniciar.

![](https://raw.githubusercontent.com/thiago-figueredo/linux-server/master/install/14.png)

**Passo 4: Primeira Inicialização**
1. **Login no Sistema**:
   - Após o reinício, você verá a tela de login do Ubuntu Server. Use as credenciais criadas durante a instalação para fazer login.
   - Parabéns! Você instalou com sucesso o Ubuntu Server 24.04 em uma máquina virtual.