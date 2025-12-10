# aula_ataque_iot

## Análise de Vulnerabilidades


Analizando esse código [código utilizado](codigo.c++) foi possível apontar diversas vulnerabilidades, entre elas :
1. A Falta de autenticação, qualquer pessoa na rede pode acessar o Web Server e modificar os GPIOs
2. Credenciais do WiFi hardcoded, as credenciais estão expostas no código, o que facilita o acesso não autorizado.
3. A comunicação HTTPS sem cripografia permite que outros interceptem os dados.

---

## Relatório Técnico de Ataques

### ATAQUE 1: Controle Não Autorizado (Falta de Autenticação)

**Passo-a-Passo:**
1. Detectar ESP32 na rede com `nmap`
2. Enviar comando HTTP (no caso foi 10.128.0.24): `curl http://10.128.0.24/26/on`
3. Controlar GPIOs sem restrição

**Probabilidade:** 🔴 ALTA (85%)
- *Justificativa: Acesso fácil, apenas navegador/curl necessário, ferramentas amplamente disponíveis*

**Impacto:** 🟠 MÉDIO-ALTO
- *Residencial: Controle indevido de iluminação/travas*
- *Industrial: Parada de produção *

**Risco:** 🔴 **ALTO**
- *Justificativa: Alta probabilidade + impacto significativo, ou seja um ataque quase inevitável em redes com varias pessoas*

---

### ATAQUE 2: Comprometimento de Rede (Credenciais WiFi Hardcoded)

**Passo-a-Passo:**
1. Obter código-fonte (Git público, vazamento ou hardware descartado)
2. Extrair credenciais WiFi do código
3. Conectar à rede e comprometer todos os dispositivos

**Probabilidade:** 🟡 BAIXA-MÉDIA (30%)
- *Justificativa: Requer vazamento prévio do código-fonte, menos provável que acesso direto à rede*

**Impacto:** 🔴 CRÍTICO
- *Residencial: Roubo de dados*
- *Empresarial: Espionagem, ransomware, multas LGPD*

**Risco:** 🟠 **MÉDIO-ALTO**
- *Justificativa: Impacto muito alto, mas probabilidade menor, ou seja um risco moderado*

---

## Tabela Consolidada - Ataques Ordenados por Risco

| Título do Ataque | Probabilidade | Impacto | Risco |
|---------|---------------|---------|-------|
| **Controle Não Autorizado** | 🔴 ALTA (85%) | 🟠 MÉDIO-ALTO | 🔴 **ALTO** |
| **Comprometimento de Rede** | 🟡 BAIXA-MÉDIA (30%) | 🔴 CRÍTICO | 🟠 **MÉDIO-ALTO** |


# video de demonstração

Esse video mostra como seria o ataque 1, onde uma pessoa não autorizada conseguiu controlar os GPIOs acessando o Web Server. 
https://youtube.com/shorts/E1-FKJS24k4