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
2. Acessar as configurações do DVWA.
3. Alterar o nível de segurança para **Low**.
4. Acessar a funcionalidade **Brute Force**.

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

