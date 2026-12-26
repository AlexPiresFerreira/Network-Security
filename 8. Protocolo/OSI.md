
## Ataques por Camada — Modelo OSI

| Camada | Nome            | Função                                     | Ataque Associado (Foco CEH)                  |
| ------ | --------------- | ------------------------------------------ | -------------------------------------------- |
| **1**  | Física          | Transmissão de sinais e meios físicos      | **Sniffing**                                 |
| **2**  | Enlace de Dados | Comunicação local e endereçamento MAC      | **Spoofing** (MAC Spoofing / Flooding)       |
| **3**  | Rede            | Roteamento e endereçamento lógico (IP)     | **Man-in-the-Middle (MITM)** / ARP Poisoning |
| **4**  | Transporte      | Entrega confiável origem–destino (TCP/UDP) | **Reconnaissance / DoS**                     |
| **5**  | Sessão          | Controle de sessões de comunicação         | **Session Hijacking**                        |
| **6**  | Apresentação    | Formatação, codificação e criptografia     | **Phishing** / SSL Stripping                 |
| **7**  | Aplicação       | Serviços consumidos pelo usuário           | **Exploit** (SQLi, XSS, etc.)                |

&gt; [!tip] Dica de Prova CEH Memorize especialmente o mapeamento clássico: **Sniffing (L1)**, **Spoofing (L2)**, **MITM (L3)**, **DoS (L4)** e **Hijacking (L5)**.

