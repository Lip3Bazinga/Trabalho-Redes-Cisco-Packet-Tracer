# Configuração dos hosts e serviços

## Endereçamento (Desktop > IP Configuration > Static, IPv4)

| Dispositivo | IP | Máscara | Gateway | DNS Server |
| --- | --- | --- | --- | --- |
| PC-1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | 172.16.3.53 |
| PC-2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | 172.16.3.53 |
| PC-3 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | 172.16.3.53 |
| PC-4 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 | 172.16.3.53 |
| Servidor-DNS | 172.16.3.53 | 255.255.255.0 | 172.16.3.1 | – |
| Web-Loja | 172.16.3.80 | 255.255.255.0 | 172.16.3.1 | 172.16.3.53 |
| Servidor-Noticias | 172.16.4.80 | 255.255.255.0 | 172.16.4.1 | 172.16.3.53 |

## Servidor-DNS (Services > DNS: On; HTTP e HTTPS: Off)

| Name | Type | Address / Host Name |
| --- | --- | --- |
| www.loja.com.br | A Record | 172.16.3.80 |
| www.noticias.com.br | A Record | 172.16.4.80 |
| promo.loja.com.br | CNAME | www.loja.com.br |

O apelido fica em `promo.loja.com.br`, e não em `loja.com.br`, porque o DNS não permite CNAME no ápice de uma zona.

## Servidores web (Services > HTTP: On; DNS: Off)

**Web-Loja – index.html**

```html
<html><body><h1>Loja</h1><p>Servido pelo Web-Loja (172.16.3.80), Datacenter A.</p></body></html>
```

**Servidor-Noticias – index.html**

```html
<html><body><h1>Noticias</h1><p>Servido pelo Servidor-Noticias (172.16.4.80), Datacenter B.</p></body></html>
```

## Cabeamento

- Entre roteadores: Copper Cross-Over (R1 G0/0–R2 G0/1, R2 G0/0–R3 G0/1, R3 G0/0–R4 G0/1, R4 G0/0–R1 G0/1).
- Roteador–switch: Copper Straight-Through (G0/2 do roteador na GigabitEthernet0/1 do switch).
- Switch–hosts: Copper Straight-Through (FastEthernet0 do host nas FastEthernet0/1 e 0/2 do switch).
