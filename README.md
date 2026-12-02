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

## 5. Vetor 3 — Auditoria de Serviço SMB e Validação de Acesso (Portas 139/445)

### Procedimento e Achados
1. **Análise de configuração do Samba:** Durante a verificação do serviço SMB no alvo (`192.168.56.102`), foram identificadas fragilidades típicas de servidores legados mal configurados:
   * Execução de versão antiga (**Samba 3.0.20-Debian**) com suporte ativo ao protocolo obsoleto **SMBv1 (`NT1`)**.
   * Exposição de metadados de contas e compartilhamentos sem autenticação prévia (*Null Session*).
   * Compartilhamento `//192.168.56.102/tmp` permitindo listagem aberta.
2. **Tratamento de dados no Linux:** Os registros coletados no laboratório foram filtrados com comandos nativos (`grep`, `cut` e `sort`) para separar contas ativas de contas de sistema desabilitadas.
3. **Validação manual com `smbclient`:** Após a simulação controlada de verificação de credenciais fracas prevista no laboratório, o acesso aos compartilhamentos foi validado manualmente via `smbclient` (exigindo o parâmetro `client min protocol=NT1` no cliente moderno, o que reforça a necessidade de desativar SMBv1 em produção), confirmando a listagem de diretórios e arquivos.

### Aprendizados
* A diferença entre tentativas concentradas em uma única conta e testes distribuídos em múltiplas contas reforça a importância de monitoramento comportamental no SIEM, além do bloqueio tradicional de conta.
* Desativar SMBv1 e sessões anônimas elimina boa parte da superfície de exposição em redes internas.

![](images/04-smb-validacao.png)

---

## 7. Estrutura do Repositório

```text
.
├── README.md
└── images/
    ├── 01-rede-ping.png
    ├── 02-ftp-medusa.png
    ├── 03-dvwa-web.png
    └── 04-smb-validacao.png
