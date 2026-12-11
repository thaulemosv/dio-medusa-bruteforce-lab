## Ataque de Força Bruta com Medusa e Kali Linux 
## Ambiente Utilizado (Pré-requisitos)

- **VirtualBox** (para rodar as máquinas virtuais)
- **Kali Linux** (máquina atacante, com o Medusa)
- **Metasploitable 2** (máquina alvo vulnerável para testes)
- **Rede Host-Only** configurada no VirtualBox nas duas VMs (mantendo o laboratório isolado da internet)
## Reconhecimento da Rede
- `ping 192.168.56.102`  
  Testa a comunicação entre o Kali e a máquina alvo na rede isolada.

- `nmap -sV -p 21,22,80,445,139 192.168.56.102`  
  Escaneia o alvo para verificar quais portas estão abertas e quais serviços rodam nelas:
  - `-p`: define quais portas específicas testar.
  - `-sV`: verifica as portas abertas para determinar o tipo de serviço e a versão que esta sendo utilizada

## Cenário 1: Força Bruta em FTP

- `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`  
  Executa tentativas automatizadas de login no serviço FTP:
  - `-h`: define o IP do alvo (host).
  - `-U`: indica o arquivo com a lista de usuários.
  - `-P`: indica o arquivo com a lista de senhas.
  - `-M`: define o módulo/serviço que será atacado (aqui, `ftp`).
  - `-t 6`: para usar 6 threads simultâneos, deixando o ataque mais rápido
 
  - ### Etapa 1 — Reconhecimento e ataque de força bruta no FTP

![Endereço IP da máquina alvo Metasploitable](images/01-ip-metasploitable.png)
![Teste de conectividade com ping a partir do Kali Linux](images/02-conectividade-ping.png)
![Varredura de portas e serviços com Nmap](images/03-nmap-portas-abertas.png)
![Tentativa inicial de login FTP sem sucesso](images/04-nmap-teste-ftp-falha.png)
![Execução do Medusa contra o serviço FTP](images/05-medusa-execucao-ftp.png)
![Credencial válida encontrada pelo Medusa no FTP](images/06-medusa-credencial-ftp.png)
![Acesso FTP autenticado com sucesso após a descoberta da credencial](images/07-acesso-ftp-sucesso.png)

## Cenário 2: Testes de Autenticação Web com Medusa e DVWA

Realizar testes de autenticação em uma aplicação web vulnerável (DVWA), utilizando o Medusa para compreender o funcionamento de tentativas automatizadas de login e identificar possíveis limitações da ferramenta.

### Ambiente utilizado

- **Kali Linux:** máquina utilizada para executar os testes.
- **DVWA (Damn Vulnerable Web Application):** aplicação web vulnerável utilizada como ambiente de laboratório.
- **Medusa:** ferramenta utilizada nos testes de autenticação.

### Preparação do ambiente

1. Acessar o DVWA utilizando as credenciais padrão do laboratório:
   - Usuário: `admin`
   - Senha: `password`
  
### Teste inicial com o módulo HTTP do Medusa

Foi realizado um teste inicial utilizando o módulo HTTP do Medusa diretamente na página `login.php` do DVWA.

Durante a execução, foi identificado o seguinte retorno:

`error code 302`

### Análise do resultado

O código HTTP 302 indica um redirecionamento. Durante o processo de autenticação, o DVWA utiliza esse mecanismo para direcionar o navegador conforme o resultado da solicitação.

O comportamento observado evidenciou uma limitação na interpretação da resposta HTTP pelo módulo utilizado do Medusa.

Esse resultado reforça a importância de analisar os códigos de resposta HTTP e compreender o funcionamento da aplicação antes de interpretar os resultados de um teste.

### Aprendizados

- Compreensão do funcionamento de autenticação em aplicações web.
- Identificação do código HTTP 302 (Found), relacionado a redirecionamentos.
- Reconhecimento de limitações práticas de ferramentas de segurança.
- Importância da análise dos resultados para evitar falsos positivos.

## Cenário 3: Enumeração SMB

### Enumeração SMB

- `enum4linux -a 192.168.56.102 | tee enum4_output.txt`
  Executa uma enumeração de informações do serviço SMB na máquina-alvo e salva os resultados em um arquivo de texto:
- `enum4linux`: ferramenta utilizada para coletar informações de sistemas que utilizam o protocolo SMB.
- `-a`: executa um conjunto amplo de verificações de enumeração.
- `192.168.56.102`: define o endereço IP da máquina-alvo.
- `|`: encaminha a saída do primeiro comando para o próximo.
- `tee`: exibe os resultados no terminal e também os grava em um arquivo.
- `enum4_output.txt`: nome do arquivo onde os resultados serão armazenados.

### Visualização dos resultados

- `less enum4_output.txt`
  Abre o arquivo gerado para visualizar as informações coletadas durante a enumeração:
- `less`: comando utilizado para visualizar arquivos de texto diretamente no terminal.
- `enum4_output.txt`: indica o arquivo que será aberto.
- `Espaço`: avança uma página.
- `b`: retorna uma página.
- `/palavra`: procura uma palavra específica no arquivo.
- `q`: encerra a visualização.

### Criação das listas de usuários e senhas

- `echo -e "user\nmsfadmin\nservice" > smb_users.txt`
  Cria um arquivo de texto contendo uma lista de usuários para utilização nos testes de autenticação:
- `echo`: comando utilizado para exibir ou gravar textos.
- `-e`: permite interpretar caracteres especiais, como `\n`.
- `\n`: representa uma quebra de linha, colocando cada usuário em uma linha separada.
- `>`: redireciona o conteúdo para um arquivo, criando-o ou sobrescrevendo seu conteúdo.
- `smb_users.txt`: nome do arquivo que armazenará a lista de usuários.



                                                                     

- `echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt`
  Cria um arquivo de texto contendo uma lista de senhas para utilização nos testes:
- `echo`: comando utilizado para exibir ou gravar textos.
- `-e`: permite interpretar caracteres especiais.
- `\n`: separa cada senha em uma linha diferente.
- `>`: redireciona o conteúdo para um arquivo, criando-o ou sobrescrevendo seu conteúdo.
- `senhas_spray.txt`: nome do arquivo que armazenará a lista de senhas.

### Realização dos testes de autenticação SMB

- `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50`
  Executa testes automatizados de autenticação no serviço SMB da máquina-alvo, utilizando as listas de usuários e senhas criadas anteriormente:
- `medusa`: ferramenta utilizada para realizar testes automatizados de autenticação.
- `-h`: define o endereço IP da máquina-alvo.
- `-U`: indica o arquivo que contém a lista de usuários.
- `-P`: indica o arquivo que contém a lista de senhas.
- `-M`: define o módulo/serviço utilizado no teste (neste caso, `smbnt`).
- `-t 2`: configura até 2 threads simultâneas por host.

### Validação das credenciais encontradas

Após executar o comando anterior, foi identificada uma possível correspondência de autenticação utilizando o usuário `msfadmin` e a senha `msfadmin`.

Para verificar se as credenciais são válidas, foi utilizado o seguinte comando:

- `smbclient -L //192.168.56.102 -U msfadmin`
  Consulta os compartilhamentos SMB disponíveis na máquina-alvo, utilizando o usuário identificado durante os testes:
- `smbclient`: ferramenta utilizada para acessar e interagir com serviços SMB.
- `-L`: solicita a listagem dos compartilhamentos disponíveis no servidor.
- `//192.168.56.102`: define o endereço IP da máquina-alvo e indica o servidor SMB.
- `-U`: especifica o usuário que será utilizado na autenticação.
- `msfadmin`: nome do usuário utilizado para realizar o teste de autenticação.

Após executar o comando, o sistema solicita a senha do usuário. Foi informada a senha `msfadmin` e pressionada a tecla Enter para concluir a autenticação.

A resposta do servidor permite verificar se as credenciais foram aceitas e se o acesso à listagem dos compartilhamentos SMB foi autorizado.

**Resultado:** a autenticação foi validada no ambiente de laboratório.
