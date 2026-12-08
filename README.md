# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o bootcamp de Cibersegurança da **Digital Innovation One (DIO)**. O objetivo é simular cenários reais de auditoria de credenciais em ambiente controlado, compreender vetores de ataque em diferentes protocolos e propor medidas defensivas de mitigação.

> **Aviso Legal:** Todos os testes e comandos documentados neste repositório foram executados exclusivamente em ambiente virtualizado local e isolado, com fins estritamente educacionais.

---

## Arquitetura do Laboratório

O ambiente foi estruturado no **Oracle VirtualBox** utilizando uma rede interna isolada (**Host-Only Adapter**), garantindo que nenhum tráfego malicioso saia para a rede externa.

| Máquina Virtual | Sistema Operacional | Função no Teste | Endereço IP |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Reconhecimento e execução dos ataques | `192.168.56.103` (`eth0`) |
| **Alvo** | Metasploitable 2 | Servidor vulnerável (FTP, HTTP/DVWA, SMB) | `192.168.56.101` |

---

## Fase 1: Reconhecimento e Enumeração (Nmap)

Antes de iniciar os ataques de força bruta, foi realizada uma varredura com o **Nmap** para identificar portas abertas, serviços ativos e possíveis vulnerabilidades no alvo.

```bash
nmap -sV -sC -p- 192.168.56.101
Principais serviços identificados:

Porta 21/tcp (FTP): vsftpd 2.3.4

Porta 80/tcp (HTTP): Apache httpd (hospedando a aplicação web DVWA)

Portas 139/445/tcp (SMB): Samba smbd 3.X

Fase 2: Execução dos Cenários de Ataque
Cenário 1: Força Bruta no Serviço FTP
Teste de autenticação automatizada contra o servidor FTP do Metasploitable 2 utilizando listas de usuários e senhas comuns.

Bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/pass.txt -M ftp -t 4
Resultado: Credenciais válidas encontradas (ex: msfadmin:msfadmin / user:user).

Validação: Acesso confirmado via cliente ftp 192.168.56.101.

Cenário 2: Automação de Tentativas em Formulário Web (DVWA)
Ataque direcionado à página de login do Damn Vulnerable Web Application (nível de segurança Low), interceptando os parâmetros da requisição POST e monitorando a mensagem de erro retornada pelo servidor.

Bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m DENY-SIGNAL:'Login failed' \
  -t 6
Parâmetros utilizados:

-M http: Módulo HTTP do Medusa.

PAGE: Caminho relativo do formulário de login.

FORM: Estrutura dos campos enviados via POST (^USER^ e ^PASS^ são substituídos dinamicamente).

DENY-SIGNAL: String que indica ao Medusa que a tentativa falhou.

-t 6: Execução com 6 threads simultâneas.

Resultado: Credencial admin:password identificada com sucesso.

Cenário 3: Password Spraying em SMB com Enumeração de Usuários
Diferente da força bruta tradicional (que testa várias senhas em um único usuário e gera bloqueios rápidos), o Password Spraying testa uma pequena lista de senhas muito comuns contra uma lista ampla de usuários válidos enumerados previamente.

Bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2 -T 50
Parâmetros utilizados:

-M smbnt: Módulo para autenticação SMB/Windows/Samba.

-t 2 -T 50: Controle de concorrência para evitar travamento do serviço ou detecção imediata.

Fase 3: Recomendações de Mitigação
Com base nas falhas exploradas, as seguintes contramedidas devem ser aplicadas em ambientes de produção:

Bloqueio de Conta e Rate Limiting: Configurar políticas de Account Lockout após N tentativas falhas consecutivas e limitar requisições por segundo (ex: uso de Fail2Ban no Linux ou regras de WAF no HTTP).

Autenticação Multifator (MFA): Exigir segundo fator de autenticação em serviços expostos, neutralizando o impacto de senhas vazadas em listas como o Weakpass.

Políticas de Senhas Fortes: Proibir senhas padrão (admin, password, msfadmin) e exigir complexidade mínima e comprimento adequado.

Desativação de Protocolos Legados e Inseguros: Substituir FTP por SFTP/FTPS (criptografados) e desativar o SMBv1, restringindo o acesso SMB apenas a sub-redes autorizadas via firewall.

Implementação de CAPTCHA e Tokens Anti-CSRF: Proteger formulários web contra automação de requisições POST.
