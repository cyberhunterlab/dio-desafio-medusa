# Simulação de Ataques de Força Bruta com Medusa, Hydra e Kali Linux

> **Aviso Legal:** Este projeto foi desenvolvido exclusivamente para fins educacionais em um ambiente de laboratório isolado (VirtualBox Host-Only), como parte do desafio prático de Cibersegurança da DIO.

## Objetivo
Demonstrar o funcionamento de técnicas de enumeração e força bruta (*brute-force* e *password spraying*) contra serviços vulneráveis hospedados no **Metasploitable 2**, utilizando o **Kali Linux**, além de apresentar medidas práticas de defesa e mitigação.

## Ambiente de Laboratório
* **Virtualizador:** Oracle VirtualBox (Rede Exclusiva de Hospedeiro / *Host-Only*)
* **Máquina Atacante:** Kali Linux
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.102`)
* **Ferramentas:** Nmap, Medusa, Enum4linux, Hydra

## Etapas Executadas

### 1. Reconhecimento e Mapeamento de Serviços (Nmap)
Identificação das portas e serviços ativos no alvo (`21/FTP`, `80/HTTP`, `139/445/SMB`):
### 2. Força Bruta no Serviço FTP (Medusa)
Teste automatizado de combinações de usuários e senhas contra o servidor FTP:
* **Resultado:** Credencial `msfadmin:msfadmin` identificada com sucesso.

### 3. Enumeração e Password Spraying em SMB (Enum4linux + Medusa)
Enumeração de contas locais seguida de teste de senha única (*password spraying*) para evitar bloqueio de contas:
### 4. Força Bruta em Formulário Web - DVWA (Hydra)
Após configurar o nível de segurança do DVWA para **Low**, foi realizado o ataque HTTP POST contra `/dvwa/login.php`:
* **Resultado:** Credencial `admin:password` identificada com sucesso.

## Medidas de Mitigação e Defesa
* **Política de Senhas Fortes:** Exigir senhas longas, complexas e proibição de credenciais padrão (`admin`, `msfadmin`, `password`).
* **Bloqueio e Limitação de Tentativas (*Rate Limiting*):** Configurar bloqueio temporário de conta após falhas consecutivas e ferramentas como **Fail2Ban** para banir IPs ofensores.
* **Autenticação Multifator (MFA):** Adicionar um segundo fator de autenticação para impedir acesso mesmo em caso de vazamento ou descoberta de senha.
* **Desativação de Protocolos Legados:** Substituir FTP por **SFTP/FTPS** e desativar versões inseguras do SMB (SMBv1).
* **Proteção em Aplicações Web:** Implementar tokens anti-CSRF, CAPTCHA após tentativas falhas e monitoramento contínuo de logs de autenticação.
