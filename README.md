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
