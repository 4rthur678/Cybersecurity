<div align="center">

# 🌐 Plataformas & Recursos Essenciais: Blue Team & Red Team

**Curadoria de ferramentas práticas, bases de conhecimento, laboratórios e inteligência de ameaças (Threat Intel) para defesa e análise de vulnerabilidades.**

![Blue Team](https://shields.io)
![Red Team](https://shields.io)
![Status](https://shields.io)

</div>

---

## 🛡️ 1. Blue Team: SOC, DFIR, Threat Intel & Hardening

| Plataforma | Categoria | Como usar na prática |
| :--- | :--- | :--- |
| **[MITRE ATT&CK](https://mitre.org)** | Framework & Matriz | A bíblia mundial do Blue Team — mapeia todas as táticas e técnicas de invasão (ex: `T1059.001`) e mostra como detectar e mitigar cada uma no Windows. |
| **[LOLBAS Project](https://github.io)** | Living Off The Land | Lista os executáveis nativos legítimos do Windows (`certutil.exe`, `rundll32.exe`, `mshta.exe`, `powershell.exe`) abusados por atacantes e como o SOC detecta cada uso. |
| **[Ultimate Windows Security](https://ultimatewindowssecurity.com)** | Event Log Encyclopedia | Enciclopédia gratuita detalhando cada **Event ID** do Windows (`4624`, `4625`, `4688`, `7045`, `1102`) com exemplos reais para investigação SOC. |
| **[CyberChef (GCHQ)](https://github.io)** | Análise & Decodificação | O "canivete suíço" do analista — decodifica scripts ofuscados em Base64, extrai hashes, analisa URLs maliciosas e limpa logs direto no navegador. |
| **[VirusTotal](https://virustotal.com)** | Threat Intelligence | Consulta imediata de hashes **SHA-256**, arquivos executáveis, domínios e URLs em dezenas de motores antivírus e sandboxes. |
| **[AbuseIPDB](https://abuseipdb.com)** | Reputação de IP | Verifica se um **IP externo** encontrado nas conexões TCP ativas do host já foi reportado por ataques de força bruta ou varredura. |
| **[Blue Team Labs Online (BTLO)](https://blueteamlabs.online)** | Laboratório Prático | Desafios práticos de investigação SOC, análise forense de memória/disco e resposta a incidentes reais. |
| **[LetsDefend](https://letsdefend.io)** | Simulador SOC | Ambiente simulado de SOC com alertas reais para triagem, análise de logs do Windows, phishing e contenção. |

---

## ⚔️ 2. Red Team: AppSec, Pentest & Análise de Vulnerabilidades

| Plataforma | Categoria | Como usar na prática |
| :--- | :--- | :--- |
| **[OWASP Top 10](https://owasp.org)** | Segurança de Código | Lista oficial das 10 falhas mais críticas em aplicações web e APIs (*Injection*, Quebra de Autenticação, SSRF) — essencial para revisão de código Python. |
| **[GTFOBins](https://github.io)** | Binários Unix/Linux | Equivalente do LOLBAS para sistemas Linux — mostra como binários nativos podem ser explorados para escalação de privilégio (*PrivEsc*). |
| **[HackTricks](https://hacktricks.wiki)** | Metodologia & Checklists | Enciclopédia técnica completa com checklists de auditoria, escalação de privilégio em Windows/Linux e análise de serviços. |
| **[TryHackMe](https://tryhackme.com)** | Trilhas & Labs Guiados | Plataforma gamificada com trilhas passo a passo tanto para defesa (**SOC Level 1/2**) quanto para segurança ofensiva. |
| **[Hack The Box](https://hackthebox.com)** | Laboratórios Avançados | Máquinas virtuais reais e cenários corporativos (*Sherlocks* para Blue Team e *Machines* para Red Team). |
| **[Exploit Database (Exploit-DB)](https://exploit-db.com)** | Provas de Conceito (PoC) | Arquivo público de falhas exploráveis e códigos **PoC** para estudar como ataques funcionam na raiz e como bloqueá-los. |
| **[CVE Details](https://cvedetails.com)** | Base de Vulnerabilidades | Pesquisa detalhada de **CVEs** recentes filtrados por fabricante (Microsoft, Python, Chrome) e nota de gravidade (**CVSS**). |

---

<div align="center">


</div>
