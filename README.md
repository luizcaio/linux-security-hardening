# linux-security-hardening
Laboratório prático de auditoria e hardening em Ubuntu 26.04 LTS com UFW, SSH, Fail2Ban e Lynis.
# Linux Security Hardening Lab (`lab-hardening-ubuntu`)

Laboratório prático de auditoria e endurecimento de sistema Linux em máquina virtual (Ubuntu 26.04 LTS, kernel 7.0.0), focado em segurança de host, proteção contra força bruta e validação com **Lynis**.

## Ambiente
- **VM:** `lab-hardening-ubuntu` (VirtualBox — 7168 MB RAM, 4 vCPUs)
- **SO:** Ubuntu 26.04.1 LTS (`x86_64`)
- **Ferramentas:** `UFW`, `OpenSSH Server`, `Fail2Ban`, `Lynis 3.1.6`

## Controles Aplicados
1. **Firewall (`UFW`):** Política padrão `deny incoming` e `allow outgoing`, liberando `22/tcp` (`SSH`) antes da ativação.
2. **SSH Hardening (`/etc/ssh/sshd_config.d/99-hardening.conf`):** Bloqueio de login direto como root (`PermitRootLogin no`), limite de tentativas (`MaxAuthTries 3`) e timeout de sessão ociosa (`ClientAliveInterval 300` / `ClientAliveCountMax 2`), validado com `sshd -t`.
3. **Proteção contra Força Bruta (`Fail2Ban` — `/etc/fail2ban/jail.local`):** Jail `sshd` ativada (`bantime = 1h`, `findtime = 10m`, `maxretry = 4`, `backend = systemd`).

## Resultados da Auditoria (Lynis 3.1.6)
- **Hardening Index:** `68`
- **Warnings:** `0` (`Great, no warnings`)
- **Suggestions:** `44`

| Controle | Configuração / Status | Comando de Validação |
| :--- | :--- | :--- |
| Firewall (`UFW`) | Ativo (`deny` entrada / `allow 22/tcp`) | `sudo ufw status verbose` |
| Serviço `SSH` | Ativo e endurecido (`PermitRootLogin no`) | `sudo sshd -t && sudo systemctl status ssh` |
| `Fail2Ban` (`sshd`) | Jail ativa (`jail.local`, `backend = systemd`) | `sudo fail2ban-client status sshd` |
| Auditoria `Lynis` | Hardening Index `68` / 0 warnings / 44 suggestions | `sudo lynis audit system` |
