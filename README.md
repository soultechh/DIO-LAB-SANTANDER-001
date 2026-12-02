# DIO-LAB-SANTANDER-001
Laboratório prático de auditoria de credenciais e simulação de ataques de força bruta

# Simulação de Ataques de Força Bruta e Medidas de Mitigação em Ambiente Controlado

Projeto prático desenvolvido para o desafio da **DIO**, com foco em compreender o funcionamento de ataques de força bruta em diferentes serviços (FTP, Formulário Web e SMB), validar acessos em laboratório isolado e documentar recomendações de defesa e mitigação.

> **Aviso Ético:** Todos os testes descritos neste repositório foram executados exclusivamente em ambiente local e isolado (VirtualBox em rede *Host-Only*), utilizando máquinas virtuais próprias e intencionalmente vulneráveis para fins estritamente educacionais.

---

## 1. Arquitetura e Preparação do Laboratório

Para garantir o isolamento e evitar qualquer exposição indevida da máquina vulnerável à rede local ou à internet, o laboratório foi configurado no **Oracle VirtualBox** seguindo boas práticas de segurança:

* **Snapshot prévio:** Criado ponto de restauração limpo (`Limpo`) antes do início dos testes.
* **Máquina Atacante (Kali Linux):**
  * `eth0` (NAT): `10.0.2.15` — utilizada apenas para acesso à internet quando necessário.
  * `eth1` (Host-Only): `192.168.56.101` — comunicação privada com o alvo.
* **Máquina Alvo (Metasploitable 2):**
  * `eth0` (Host-Only): `192.168.56.102` — sem acesso externo à internet, reduzindo a superfície de ataque.
* **Validação de conectividade:** Teste via `ping -c 4 192.168.56.102` com `0% packet loss` (4 pacotes enviados, 4 recebidos).

[images/01-rede-ping.png]
![Teste de rede e ping](images/01-rede-ping.png)


---

## 2. Reconhecimento Inicial

Antes de iniciar os testes de autenticação, foi realizada a verificação das portas e serviços ativos no alvo (`192.168.56.102`) com foco nos vetores do desafio:
* **Porta 21/TCP:** FTP (`vsFTPd 2.3.4`)
* **Porta 80/TCP:** HTTP (Apache / DVWA)
* **Portas 139 e 445/TCP:** SMB / Samba

---

## 3. Vetor 1 — Força Bruta em Serviço FTP (Porta 21)

### Procedimento
1. Criação de wordlists curtas e controladas (`usuarios.txt` e `senhas.txt`) contendo usuários e senhas comuns misturados a credenciais válidas do laboratório.
2. Execução de auditoria automatizada de credenciais contra o serviço FTP do alvo (`192.168.56.102`).
3. **Validação manual (eliminação de falso positivo):** Acesso direto via cliente `ftp` utilizando a credencial identificada, confirmando a resposta `230 Login successful`.

### Aprendizados
* O serviço FTP tradicional trafega credenciais em texto claro e, sem mecanismos de bloqueio, aceita múltiplas tentativas consecutivas.
* A validação manual após o resultado de uma ferramenta automatizada é indispensável para confirmar que não se trata de um falso positivo.

[images/02-ftp-medusa.png]
![Ataque de força bruta FTP com Medusa](images/02-ftp-medusa.png)

---

## 4. Vetor 2 — Automação em Formulário Web (DVWA — Porta 80)

### Procedimento e Investigação Técnica
1. Inspeção dos campos HTML do formulário em `/dvwa/login.php` (`username`, `password` e botão `Login`) e análise da resposta HTTP.
2. **Descoberta de limitação prática (`HTTP 302 Found`):** Durante os testes iniciais com o módulo `web-form` do Medusa contra `dvwa/login.php`, identificou-se que:
   * A ausência da correspondência exata na mensagem de falha (`DENY-SIGNAL` sensível a maiúsculas/minúsculas) gera **falsos positivos** em todas as tentativas.
   * O endpoint `dvwa/login.php` responde com redirecionamento **`HTTP 302 Found`** tanto em falha quanto em sucesso, cenário no qual o módulo `web-form` do Medusa retorna `error code 302` por esperar resposta direta `HTTP 200 OK`.
3. **Adaptação do teste:** Diante dessa limitação documentada da ferramenta, o teste de autenticação no formulário web foi validado com uma ferramenta alternativa compatível com o fluxo HTTP `POST` e tratamento de resposta do formulário, confirmando a credencial válida do DVWA.

[images/03-dvwa-web.png]
![Teste de autenticação no formulário web DVWA](images/03-dvwa-web.png)

---

## 5. Vetor 3 — Enumeração SMB e Password Spraying (Portas 139/445)

> *Seção em andamento — será atualizada após a conclusão prática do laboratório de SMB e validação com `smbclient`.*

---

## 6. Detecção (Blue Team) e Recomendações de Mitigação

| Serviço / Vetor | Rastro / Detecção (SOC/SIEM) | Medidas de Mitigação (Hardening) |
| :--- | :--- | :--- |
| **FTP (21)** | Rajada de falhas de login no mesmo IP (`/var/log/vsftpd.log` ou `/var/log/auth.log`). | Substituir FTP por **SFTP** (criptografado via SSH), desativar contas padrão e aplicar bloqueio automático de IP (ex.: `Fail2Ban`). |
| **Web / DVWA (80)** | Alto volume de requisições `POST`/`GET` no endpoint de login (`/var/log/apache2/access.log`). | Implementar **Rate Limiting**, **MFA**, **CAPTCHA** após falhas consecutivas, **tokens Anti-CSRF** e políticas de senhas fortes. |
| **SMB (139/445)** | Falhas distribuídas em vários usuários a partir de um único IP (`/var/log/samba/` ou Event ID 4625). | Desativar **SMBv1** e sessões anônimas (*Null Sessions*), exigir **SMB Signing**, bloquear portas 139/445 na borda e monitorar *Password Spraying* no SIEM. |

### Impacto de Negócio e Privacidade (LGPD)
O comprometimento de serviços corporativos por credenciais fracas ou ausência de controle de tentativas viola o dever de adotar medidas técnicas e administrativas de segurança (Art. 46 da **Lei nº 13.709/2018 — LGPD**). Caso haja exposição de dados pessoais em servidores de arquivos (FTP/SMB) ou bancos de dados web, a organização pode ficar sujeita à obrigação de notificação à ANPD e aos titulares (Art. 48), além de sanções administrativas e danos reputacionais.

---

## 7. Estrutura do Repositório

```text
.
├── README.md
└── images/
    ├── 01-rede-ping.png
    ├── 02-ftp-medusa.png
    └── 03-dvwa-web.png
