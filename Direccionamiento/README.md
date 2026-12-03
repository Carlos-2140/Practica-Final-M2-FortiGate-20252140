# Direccionamiento IP

**Práctica Final — Laboratorio M2: Protección de un servidor web publicado**  
**Estudiante:** Carlos Ariel  
**Matrícula:** 20252140

## 1. Esquema de direccionamiento

Se utiliza la red privada 10.21.40.0/24, basada en los últimos cuatro dígitos de la matrícula (21 y 40), subdividida en redes /26. La red de administración es independiente.

| Segmento | Red/CIDR | Máscara | Rango utilizable | Broadcast |
|---|---|---|---|---|
| Red externa simulada | 10.21.40.0/26 | 255.255.255.192 | 10.21.40.1 – 10.21.40.62 | 10.21.40.63 |
| Tránsito ISP–FortiGate | 10.21.40.64/26 | 255.255.255.192 | 10.21.40.65 – 10.21.40.126 | 10.21.40.127 |
| DMZ | 10.21.40.128/26 | 255.255.255.192 | 10.21.40.129 – 10.21.40.190 | 10.21.40.191 |
| Administración | 192.168.198.0/24 | 255.255.255.0 | 192.168.198.1 – 192.168.198.254 | 192.168.198.255 |

## 2. Direcciones asignadas

| Dispositivo | Interfaz | Dirección IP | Prefijo | Puerta de enlace del equipo final |
|---|---|---|---|---|
| Kali Linux | eth0 | 10.21.40.10 | /26 | 10.21.40.1 |
| Router ISP | FastEthernet0/0 | 10.21.40.1 | /26 | — |
| Router ISP | FastEthernet1/0 | 10.21.40.65 | /26 | — |
| FGT-20252140 | port3 (WAN) | 10.21.40.66 | /26 | — |
| FGT-20252140 | port2 (DMZ) | 10.21.40.129 | /26 | — |
| FGT-20252140 | port1 (ADMIN) | 192.168.198.130 | /24 | — |
| WEB-DVWA (Ubuntu) | ens3 | 10.21.40.130 | /26 | 10.21.40.129 |
| ADMIN-GUI (Windows 10) | Ethernet | 192.168.198.10 | /24 | Sin puerta de enlace |

## 3. Enrutamiento

El router ISP conecta directamente los segmentos externo y de tránsito. FortiGate utiliza la siguiente ruta estática de retorno hacia la red externa:

| Destino | Siguiente salto | Interfaz |
|---|---|---|
| 10.21.40.0/26 | 10.21.40.65 | port3 |

## 4. Dirección IP virtual (VIP)

| Parámetro | Valor |
|---|---|
| Nombre | VIP-DVWA-HTTP |
| Interfaz externa | port3 |
| IP externa | 10.21.40.67 |
| IP interna | 10.21.40.130 |
| Protocolo | TCP |
| Puerto externo | 80 |
| Puerto interno | 80 |

La VIP publica el servicio HTTP del servidor DVWA en la red externa simulada. La dirección 10.21.40.67 es una IP virtual de publicación, no una dirección asignada físicamente a una interfaz.

## 5. Red administrativa

Windows 10 se conecta directamente a port1 de FortiGate para acceder a la interfaz gráfica mediante HTTPS en 192.168.198.130. Esta red no forma parte del trayecto de publicación del servidor web.

Todas las direcciones pertenecen a un laboratorio aislado en GNS3; la red externa representa Internet de forma simulada.
