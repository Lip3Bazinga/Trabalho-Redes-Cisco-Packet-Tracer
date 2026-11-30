# Rede corporativa com roteamento OSPF e serviços HTTP e DNS

Projeto da disciplina **Redes de Computadores (5954019)**, USP – FFCLRP, ministrada pelo Prof. Dr. Cléver Ricardo Guareis de Farias. O cenário foi modelado e simulado no **Cisco Packet Tracer**.

| Grupo 3 | NUSP |
| --- | --- |
| Filipe Pio Magalhães | 14756232 |
| Taiane Lopes de Oliveira Terassaka | 1181491 |

**Protocolos de aplicação atribuídos:** HTTP e DNS
**Protocolo de roteamento:** OSPF (estado de enlace)

📄 **Relatório completo:** [Relatorio_Projeto_Redes_Grupo3.pdf](Relatorio_Projeto_Redes_Grupo3.pdf)
📋 **Enunciado do projeto:** [docs/Enunciado_Projeto_Redes_2026.pdf](docs/Enunciado_Projeto_Redes_2026.pdf)
🖧 **Arquivo do Packet Tracer:** [projeto-redes.pkt](projeto-redes.pkt)

---

## Cenário

Uma empresa com quatro unidades interligadas por quatro roteadores em anel:

- **Matriz** e **Filial**: redes dos usuários.
- **Datacenter A**: servidor DNS da empresa e o site `www.loja.com.br`.
- **Datacenter B**: o site `www.noticias.com.br`.

Os usuários acessam os sites pelo nome. Cada acesso começa com a resolução DNS (UDP 53), segue com a conexão TCP e termina com a troca HTTP (TCP 80). O anel garante dois caminhos entre quaisquer unidades. O enlace R1–R4 tem custo OSPF 10, o que o torna o caminho de backup.

![Topologia lógica](diagramas/01_topologia_logica.png)

## Requisitos do enunciado

| Requisito | Como foi atendido |
| --- | --- |
| Várias redes, roteadores, switches e sistemas finais, com caminhos alternativos | 4 roteadores Cisco 2911 em anel, 4 switches 2960, 4 LANs, 4 PCs e 3 servidores |
| Roteamento dinâmico, com análise de tabelas, de caminhos e de desativação de enlaces | OSPF em área única; `show ip route`, `tracert` e TTL; desativação do enlace R1–R2 |
| Dois protocolos de aplicação com interação cliente-servidor | DNS (registros A e CNAME) e HTTP (dois servidores web) |
| Simulação e análise da transmissão de pacotes | Modo Simulation: sequência DNS → TCP → HTTP e encapsulamento salto a salto |

## Endereçamento

| Enlace / LAN | Sub-rede | Observação |
| --- | --- | --- |
| R1 G0/0 – R2 G0/1 | 10.0.12.0/30 | caminho principal, custo 1 |
| R2 G0/0 – R3 G0/1 | 10.0.23.0/30 | custo 1 |
| R3 G0/0 – R4 G0/1 | 10.0.34.0/30 | custo 1 |
| R4 G0/0 – R1 G0/1 | 10.0.14.0/30 | backup, custo 10 |
| Matriz (R1 G0/2) | 192.168.1.0/24 | PC-1 .10, PC-2 .11 |
| Filial (R2 G0/2) | 192.168.2.0/24 | PC-3 .10, PC-4 .11 |
| Datacenter A (R3 G0/2) | 172.16.3.0/24 | Servidor-DNS .53, Web-Loja .80 |
| Datacenter B (R4 G0/2) | 172.16.4.0/24 | Servidor-Noticias .80 |

Em todas as LANs o gateway é o `.1`, e todos os hosts usam o DNS `172.16.3.53`. As configurações completas estão em [`configs/`](configs).

## Principais resultados

| Simulação | Resultado |
| --- | --- |
| Convergência OSPF | Cada roteador formou adjacência `FULL` com seus 2 vizinhos |
| Caminho principal | PC-1 → Web-Loja por R1 → R2 → R3, custo 3 (`[110/3] via 10.0.12.2`) |
| Custo × saltos | Para o Datacenter B, o OSPF prefere R1 → R2 → R3 → R4 (custo 4) ao enlace direto R1–R4 (custo 11) |
| Falha do enlace R1–R2 | Reconvergência automática para R1 → R4 → R3 (`[110/12] via 10.0.14.2`), com o site ainda acessível |
| DNS + HTTP | DNS em 1 RTT (UDP 1044 → 53), handshake TCP em 1 RTT, requisição e resposta HTTP em 1 RTT (TCP 1041 → 80), encerramento com FIN |
| Encapsulamento | No R2 os MACs mudam (R1→R2 vira R2→R3), o IP 192.168.1.10 → 172.16.3.80 não muda, e o TTL cai de 127 para 126 |

![Caminho antes e depois da falha](diagramas/02_caminho_antes_depois_falha.png)

![Sequência DNS, TCP e HTTP](diagramas/03_sequencia_dns_tcp_http.png)

## Como abrir e testar

1. Abra `projeto-redes.pkt` no Cisco Packet Tracer e espere uns 40 segundos para o OSPF convergir.
2. Na CLI de qualquer roteador: `show ip ospf neighbor` (2 vizinhos `FULL`) e `show ip route`.
3. No PC-1 (Desktop > Command Prompt):
   ```
   ping 172.16.3.80
   tracert 172.16.3.80
   nslookup www.loja.com.br
   ```
4. No PC-1 (Desktop > Web Browser): abra `www.loja.com.br`, `www.noticias.com.br` e `promo.loja.com.br`.
5. **Teste de falha**, na CLI do R1:
   ```
   configure terminal
   interface GigabitEthernet0/0
   shutdown
   end
   ```
   Rode `tracert 172.16.3.80` no PC-1: o caminho passa a ser pelo R4. Para restaurar, repita os comandos com `no shutdown`.
6. **Modo Simulation:** deixe só os filtros DNS (aba IPv4), HTTP e TCP (aba Misc), clique em Go no navegador do PC-1 e depois em Play.

## Estrutura do repositório

```
.
├── README.md
├── Relatorio_Projeto_Redes_Grupo3.pdf    relatório final
├── projeto-redes.pkt                     topologia do Cisco Packet Tracer
├── configs/                              configuração de cada roteador e dos serviços
│   ├── R1.txt  R2.txt  R3.txt  R4.txt
│   └── servicos.md                       IPs dos hosts, registros DNS e páginas HTML
├── diagramas/                            diagramas usados no relatório
├── prints/                               capturas das configurações e simulações
└── docs/
    ├── Enunciado_Projeto_Redes_2026.pdf  descrição do projeto (enunciado)
    └── Relatorio_Projeto_Redes_Grupo3.docx  versão editável do relatório
```

### Prints

| Arquivo | Conteúdo |
| --- | --- |
| `01` | Topologia no Packet Tracer |
| `02a`–`02d` | Configuração de R1 a R4 pela CLI |
| `03` | `show cdp neighbors`, usado para achar os cabos trocados na primeira montagem |
| `04` | `show ip ospf neighbor` nos 4 roteadores |
| `05`–`07` | Tabela de rotas do R1, ping e tracert com a rede normal |
| `08`–`13` | Desativação do enlace R1–R2: queda do vizinho, rotas, tracert, topologia e site no ar |
| `14a`–`14c` | Lista de eventos do modo Simulation (DNS, TCP, HTTP) |
| `15a`–`15b` | Camadas da consulta DNS e da requisição HTTP no PC-1 |
| `16a`–`16c` | Camadas e detalhes do PDU HTTP na entrada e na saída do R2 |

## Limitações

- **DNS com um único servidor.** A hierarquia raiz → TLD → autoritativo é discutida no relatório, mas não foi modelada.
- **Recursos que o simulador não reproduz:** cache de proxy, cookies, HTTP/2 e TTL dos registros DNS.
- **Tempos da simulação:** são do relógio do simulador e não medem atrasos reais.

## Referências

- Slides da disciplina Redes de Computadores (Aulas 01 a 07), Prof. Cléver R. G. de Farias.
- KUROSE, J. F.; ROSS, K. W. *Redes de computadores e a Internet: uma abordagem top-down*. 8. ed. Pearson, 2021.
- RFC 1034 e RFC 1035 (DNS), RFC 2616 (HTTP/1.1), RFC 2328 (OSPFv2).
