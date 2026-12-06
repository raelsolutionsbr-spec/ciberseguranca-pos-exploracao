# 🔍 Guia de Estudos: Pós-Exploração, Escalonamento de Privilégios e Persistência

Este repositório documenta os conceitos fundamentais estudados na aula de **Pós-Exploração** do Bootcamp de Cibersegurança da [Digital Innovation One (DIO)](https://dio.me), conectando as etapas do ciclo de vida de um teste de intrusão às práticas de defesa e remediação (*Blue Team*).

---

## 🧭 1. O que é Pós-Exploração?

A fase de **Pós-Exploração** engloba todas as ações analisadas e executadas **após a obtenção de uma sessão inicial** em um sistema (seja por um shell padrão ou por um ambiente interativo como o *Meterpreter*).

Dentro do ciclo completo de um Pentest, a pós-exploração tem um papel estratégico: **mensurar o real impacto de uma falha para o negócio** antes de avançar para a documentação e correção:

```
1. Setup ➔ 2. Discovery ➔ 3. Enumeration ➔ 4. Detection ➔ 5. Exploitation
                                                                 ⬇️
10. Final Testing ⬅️ 9. Remediation ⬅️ 8. Read-Out ⬅️ 7. Reporting ⬅️ 6. Post Exploitation
```

---

## 📈 2. Etapa 1: Escalonamento de Privilégios (*Privilege Escalation*)

Quando um invasor ou testador consegue o primeiro acesso a um sistema, geralmente entra com permissões limitadas (uma conta de usuário comum ou conta de serviço de aplicativo).

* **Objetivo do Escalonamento:** Elevar o nível de acesso dessa conta inicial até atingir privilégios máximos (**Administrador / SYSTEM** no Windows ou **root** no Linux).
* **Por que é crítico?** Com privilégios elevados, torna-se possível acessar áreas protegidas do sistema, modificar configurações de segurança e ler dados confidenciais.

### Como a Defesa Mitiga (Blue Team)
* **Princípio do Menor Privilégio (PoLP):** Contas de serviço e usuários comuns nunca devem possuir permissões administrativas desnecessárias.
* **Gestão de Patches e Configurações:** Corrigir serviços com permissões incorretas (*unquoted service paths*, permissões frouxas em pastas do sistema) e manter o sistema operacional atualizado.

---

## 🗂️ 3. Etapas 2 e 3: Coleta de Informações e Módulos de Pós-Exploração

Na etapa de avaliação pós-comprometimento, frameworks de auditoria organizam suas capacidades em categorias conceituais para mapear o ambiente interno:

| Categoria Conceitual | O que busca avaliar no ambiente | Contramedida Defensiva |
|---|---|---|
| **Information Gathering** | Mapear rede interna, interfaces, processos ativos e softwares instalados. | Segmentação de rede (VLANs) e restrição de ferramentas nativas de reconhecimento. |
| **Privilege Escalation Modules** | Identificar brechas locais de permissão ou configurações vulneráveis no Windows/Linux. | Auditoria contínua de permissões locais, UAC e políticas de GPO. |
| **Extract Credentials** | Avaliar se hashes ou senhas estão expostos na memória ou em arquivos locais. | Habilitar **Windows Credential Guard**, proteção de LSA e rotação de senhas. |
| **Spy / Capture** | Demonstrar riscos de captura de tela, áudio ou entrada de teclado em endpoints comprometidos. | Soluções de **EDR (Endpoint Detection and Response)** que bloqueiam comportamentos anômalos em memória. |

> **Nota sobre o Meterpreter:** Trata-se de um payload avançado do Metasploit que opera em memória RAM por meio de injeção de DLL, reduzindo rastros diretos no disco rígido. Isso reforça a importância de monitoramento comportamental e análise de memória (*Memory Forensics*), além de antivírus tradicionais.

---

## 🔄 4. Etapa 4: Persistência de Sessão

A **Persistência** consiste em mecanismos utilizados para manter o acesso a um sistema comprometido mesmo após reinicializações da máquina ou quedas temporárias de rede.

* **Na prática de ataques reais:** Cibercriminosos criam tarefas agendadas, novos serviços, chaves de inicialização no Registro do Windows ou contas ocultas para garantir retorno ao ambiente.
* **Na prática de Pentest Ético:** Essa etapa serve para demonstrar se os sistemas de monitoramento da empresa conseguem detectar modificações suspeitas de inicialização e conexões persistentes (*beaconing*).

### Como Detectar e Bloquear Persistência
* **Monitoramento de Integridade e Logs:** Acompanhar criação de novos serviços (Event ID `7045` no Windows), tarefas agendadas (`4698`) e alterações em chaves `Run/RunOnce` do Registro.
* **Firewall de Saída (*Egress Filtering*):** Bloquear conexões de saída não autorizadas impede que um ouvinte persistente consiga se comunicar com servidores externos de Comando e Controle (C2).

---

## 🎯 5. Conexão com o Relatório e a Remediação

Como mostra o ciclo do Pentest, o trabalho técnico de pós-exploração não termina na coleta de evidências — ele existe para alimentar diretamente as fases de **Reporting (Relatório)**, **Read-Out (Apresentação de Resultados)**, **Remediation (Correção)** e **Final Testing (Reteste)**.

---

## ⚖️ Aviso Ético
Todo o conteúdo deste repositório tem finalidade estritamente educacional e defensiva, voltado para a compreensão do ciclo de ameaças e aplicação de controles de segurança em ambientes corporativos.
