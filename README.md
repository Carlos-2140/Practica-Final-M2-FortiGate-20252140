## Video de demostración (YouTube)

# Práctica Final — Laboratorio M2
## Protección de un servidor web publicado con FortiGate

**Estudiante:** Carlos Ariel  
**Matrícula:** 20252140  
**Entorno:** GNS3  
**FortiOS:** 7.0.9

## Propósito del laboratorio

Publicar una aplicación web vulnerable (DVWA) en una red externa simulada y protegerla mediante un firewall FortiGate. La práctica integra traducción de direcciones mediante VIP y Port Forwarding, inspección WAF, prevención de intrusiones con cuarentena automática y mitigación de anomalías DoS. Las pruebas se realizaron dentro de un entorno de laboratorio aislado; la aplicación vulnerable no se publicó en Internet real. La configuración de las funciones de FortiGate se realizó mediante su interfaz gráfica.

## Topología de red

![Topología del laboratorio en GNS3](Topologia/Topologia.png)

El tráfico de prueba sigue el trayecto Kali → router Cisco ISP → FortiGate → servidor Ubuntu con DVWA. Windows 10 está conectado directamente a port1 de FortiGate y se utiliza únicamente para la administración mediante GUI, en una red independiente del tráfico de publicación.

```mermaid
flowchart LR
    K["Kali: Carlos-20252140<br/>10.21.40.10/26"]
    R["Cisco ISP-20252140<br/>f0/0: 10.21.40.1/26<br/>f1/0: 10.21.40.65/26"]
    F["FGT-20252140<br/>FortiOS 7.0.9<br/>VIP 10.21.40.67:80<br/>WAF / IPS / DoS"]
    S["WEB-DVWA<br/>10.21.40.130/26<br/>HTTP TCP/80"]
    A["ADMIN-GUI / Windows 10<br/>192.168.198.10/24"]
    K --- R
    R ---|"port3: 10.21.40.66/26"| F
    F ---|"port2: 10.21.40.129/26"| S
    F ---|"port1: 192.168.198.130/24"| A
```

## Tabla de direccionamiento

Se utiliza 10.21.40.0/24, tomando los últimos cuatro dígitos de la matrícula 20252140 (21 y 40). Esta red se divide en subredes /26. La administración utiliza una red independiente.

| Segmento | Red | Máscara |
|---|---|---|
| Red externa simulada | 10.21.40.0/26 | 255.255.255.192 |
| Tránsito ISP–FortiGate | 10.21.40.64/26 | 255.255.255.192 |
| DMZ | 10.21.40.128/26 | 255.255.255.192 |
| Administración | 192.168.198.0/24 | 255.255.255.0 |

| Equipo | Interfaz | Dirección IP / prefijo | Puerta de enlace del equipo final |
|---|---|---|---|
| Kali Linux | eth0 | 10.21.40.10/26 | 10.21.40.1 |
| ISP-20252140 | FastEthernet0/0 | 10.21.40.1/26 | — |
| ISP-20252140 | FastEthernet1/0 | 10.21.40.65/26 | — |
| FGT-20252140 | port3 (WAN) | 10.21.40.66/26 | — |
| FGT-20252140 | port2 (DMZ) | 10.21.40.129/26 | — |
| FGT-20252140 | port1 (ADMIN) | 192.168.198.130/24 | — |
| WEB-DVWA | ens3 | 10.21.40.130/26 | 10.21.40.129 |
| ADMIN-GUI | Ethernet | 192.168.198.10/24 | Sin puerta de enlace |
| VIP-DVWA-HTTP | Virtual (port3) | 10.21.40.67 | — |

La ruta estática de retorno de FortiGate hacia 10.21.40.0/26 utiliza el siguiente salto 10.21.40.65 por port3. El router ISP conecta directamente las redes externa y de tránsito.

[Consultar el esquema completo de direccionamiento](Direccionamiento/README.md)

---

## 1. Direccionamiento y conectividad base (1 punto)

Los equipos de red se identifican con la matrícula: FGT-20252140 e ISP-20252140. Se verificó el direccionamiento de las interfaces, la ruta de retorno, la conectividad ICMP y la disponibilidad del servidor Apache y de MariaDB.

#### 1.1 Información del sistema

![Información del sistema](Evidencias/01-Direccionamiento-y-Conectividad/01-FortiGate-Sistema.png)

**Descripción:** El panel Status identifica FGT-20252140 y FortiOS 7.0.9 build0444.

#### 1.2 Interfaces de administración y DMZ

![Interfaces de administración y DMZ](Evidencias/01-Direccionamiento-y-Conectividad/02-Interfaces-ADMIN-DMZ.png)

**Descripción:** Vista general de las interfaces de administración y del servidor web.

#### 1.3 Interfaz WAN

![Interfaz WAN](Evidencias/01-Direccionamiento-y-Conectividad/03-Interfaces-WAN.png)

**Descripción:** Listado de la interfaz Wan-ISP (port3).

#### 1.4 Configuración de port1

![Configuración de port1](Evidencias/01-Direccionamiento-y-Conectividad/04-Port1-ADMIN.png)

**Descripción:** Interfaz ADMIN-GUI con dirección manual 192.168.198.130/24; acceso administrativo HTTP, HTTPS y PING según la captura.

#### 1.5 Configuración de port2

![Configuración de port2](Evidencias/01-Direccionamiento-y-Conectividad/05-Port2-DMZ.png)

**Descripción:** Interfaz DMZ-WEB con dirección 10.21.40.129/26 y PING habilitado.

#### 1.6 Configuración de port3

![Configuración de port3](Evidencias/01-Direccionamiento-y-Conectividad/06-Port3-WAN.png)

**Descripción:** Interfaz Wan-ISP con dirección 10.21.40.66/26 y PING como acceso administrativo.

#### 1.7 Ruta estática de retorno

![Ruta estática de retorno](Evidencias/01-Direccionamiento-y-Conectividad/07-Ruta-Estatica.png)

**Descripción:** Ruta 10.21.40.0/26 vía 10.21.40.65 por port3, habilitada.

#### 1.8 Conectividad desde Kali hacia FortiGate

![Conectividad desde Kali hacia FortiGate](Evidencias/01-Direccionamiento-y-Conectividad/08-Kali-Ping-FortiGate.png)

**Descripción:** Comprobación ICMP desde el segmento externo simulado.

#### 1.9 Hostname e interfaces del router

![Hostname e interfaces del router](Evidencias/01-Direccionamiento-y-Conectividad/09-ISP-Interfaces.png)

**Descripción:** ISP-20252140 presenta FastEthernet0/0 (10.21.40.1) y FastEthernet1/0 (10.21.40.65) en estado up/up.

#### 1.10 Direccionamiento y conectividad de Kali

![Direccionamiento y conectividad de Kali](Evidencias/01-Direccionamiento-y-Conectividad/10-Kali-Direccionamiento.png)

**Descripción:** Carlos-20252140 utiliza eth0 con 10.21.40.10/26 y gateway 10.21.40.1. El ping al ISP registra cuatro respuestas y 0 % de pérdida.

#### 1.11 Direccionamiento y conectividad del servidor

![Direccionamiento y conectividad del servidor](Evidencias/01-Direccionamiento-y-Conectividad/11-Ubuntu-Conectividad.png)

**Descripción:** WEB-DVWA utiliza ens3 con 10.21.40.130/26 y gateway 10.21.40.129. El ping al gateway registra cuatro respuestas y 0 % de pérdida.

#### 1.12 Servicios web y base de datos

![Servicios web y base de datos](Evidencias/01-Direccionamiento-y-Conectividad/12-Ubuntu-Servicios.png)

**Descripción:** Ubuntu 24.04.5 LTS, Apache 2.4.58, PHP 8.3.6 y MariaDB 10.11.14. Apache y MariaDB están activos; Apache escucha en TCP/80.

---

## 2. Publicación del servidor mediante VIP (2 puntos)

Se creó una IP virtual en la WAN para publicar únicamente HTTP mediante Port Forwarding. La política PUBLICACION-DVWA permite el servicio HTTP desde port3 hacia port2, con destino a la VIP, inspección Proxy-based y NAT de origen deshabilitado.

| Parámetro | Valor |
|---|---|
| VIP | VIP-DVWA-HTTP |
| Dirección externa | 10.21.40.67 |
| Dirección interna | 10.21.40.130 |
| Protocolo | TCP |
| Puerto externo / interno | 80 / 80 |
| Política | PUBLICACION-DVWA |
| Servicio permitido | HTTP |
| Acción | ACCEPT |

El acceso legítimo a DVWA fue exitoso. El escaneo completo TCP identificó un único puerto abierto, 80/tcp; 113/tcp respondió como cerrado y los demás quedaron filtrados. No se detectaron otros servicios TCP accesibles. La prueba no constituye un escaneo exhaustivo de UDP.

#### 2.1 Objeto VIP

![Objeto VIP](Evidencias/02-Publicacion-VIP/01-VIP-Listado.png)

**Descripción:** Listado de VIP-DVWA-HTTP, asociado a port3.

#### 2.2 Traducción de destino y puerto

![Traducción de destino y puerto](Evidencias/02-Publicacion-VIP/02-VIP-Port-Forwarding.png)

**Descripción:** IP externa 10.21.40.67, destino 10.21.40.130, protocolo TCP y puerto 80 externo e interno.

#### 2.3 Regla de publicación

![Regla de publicación](Evidencias/02-Publicacion-VIP/03-Politica-Listado.png)

**Descripción:** PUBLICACION-DVWA permite HTTP entre WAN y DMZ con los perfiles de protección asociados.

#### 2.4 Parámetros de la regla

![Parámetros de la regla](Evidencias/02-Publicacion-VIP/04-Politica-Publicacion.png)

**Descripción:** Origen all, destino VIP-DVWA-HTTP, servicio HTTP, acción ACCEPT, inspección Proxy-based y NAT de origen deshabilitado.

#### 2.5 Perfiles y registro de tráfico

![Perfiles y registro de tráfico](Evidencias/02-Publicacion-VIP/05-Perfiles-Aplicados.png)

**Descripción:** WAF e IPS asociados a la regla con certificate-inspection y registro All Sessions.

#### 2.6 Acceso a la aplicación publicada

![Acceso a la aplicación publicada](Evidencias/02-Publicacion-VIP/06-DVWA-Publicado.png)

**Descripción:** Acceso al servicio web DVWA desde el segmento externo a través de la VIP.

#### 2.7 Escaneo de todos los puertos TCP

![Escaneo de todos los puertos TCP](Evidencias/02-Publicacion-VIP/07-Nmap-Puertos-TCP.png)

**Descripción:** El escaneo de 65 535 puertos identifica TCP/80 abierto, TCP/113 cerrado y 65 533 filtrados.

#### 2.8 Respuesta HTTP legítima

![Respuesta HTTP legítima](Evidencias/02-Publicacion-VIP/08-HTTP-200.png)

**Descripción:** La solicitud legítima al servidor publicado devuelve HTTP 200.

---

## 3. Protección WAF (2 puntos)

El perfil WAF-DVWA-20252140 se aplicó a PUBLICACION-DVWA utilizando inspección Proxy-based. Se activaron las firmas de SQL Injection y Cross Site Scripting, incluidas sus variantes Extended, con acción Block. Durante las pruebas se verificó el acceso legítimo a la aplicación y el bloqueo de solicitudes maliciosas.

| Prueba | Firma registrada | Event ID | Acción |
|---|---|---|---|
| SQL Injection | SQL Injection (Extended) | 40000040 | blocked |
| XSS reflejado | Cross Site Scripting | 10000057 | blocked |

#### 3.1 Perfil WAF personalizado

![Perfil WAF personalizado](Evidencias/03-Proteccion-WAF/01-WAF-Listado.png)

**Descripción:** Listado del perfil WAF-DVWA-20252140.

#### 3.2 Firmas de protección web

![Firmas de protección web](Evidencias/03-Proteccion-WAF/02-WAF-Firmas.png)

**Descripción:** Cross Site Scripting, Cross Site Scripting (Extended), SQL Injection y SQL Injection (Extended) habilitadas con acción Block.

#### 3.3 Registro local

![Registro local](Evidencias/03-Proteccion-WAF/03-Registro-Local.png)

**Descripción:** Almacenamiento local de registros habilitado.

#### 3.4 Eventos del WAF

![Eventos del WAF](Evidencias/03-Proteccion-WAF/04-WAF-Logs.png)

**Descripción:** Listado de eventos bloqueados procedentes de 10.21.40.10.

#### 3.5 Detalle del evento XSS

![Detalle del evento XSS](Evidencias/03-Proteccion-WAF/05-XSS-Log.png)

**Descripción:** Cross Site Scripting, Event ID 10000057, perfil WAF-DVWA-20252140 y acción blocked.

#### 3.6 Detalle del evento SQL Injection

![Detalle del evento SQL Injection](Evidencias/03-Proteccion-WAF/06-SQL-Injection-Log.png)

**Descripción:** SQL Injection (Extended), Event ID 40000040, perfil WAF-DVWA-20252140 y acción blocked.

#### 3.7 Bloqueo SQL Injection en el navegador

![Bloqueo SQL Injection en el navegador](Evidencias/03-Proteccion-WAF/07-SQL-Injection-Bloqueo.png)

**Descripción:** Página de bloqueo de FortiGate durante la prueba en DVWA.

#### 3.8 Bloqueo XSS en el navegador

![Bloqueo XSS en el navegador](Evidencias/03-Proteccion-WAF/08-XSS-Bloqueo.png)

**Descripción:** Página de bloqueo de FortiGate durante la prueba XSS reflejada.

#### 3.9 Consulta legítima

![Consulta legítima](Evidencias/03-Proteccion-WAF/09-Consulta-Legitima.png)

**Descripción:** Comprobación del acceso normal al módulo de consulta de DVWA.

---

## 4. IPS y cuarentena automática (2 puntos)

Se creó el sensor IPS-DVWA-20252140 y se aplicó a la regla PUBLICACION-DVWA. La firma HTTP.URI.SQL.Injection se configuró con acción Quarantine durante cinco minutos. Las evidencias demuestran la detección del ataque, su descarte y la incorporación automática de la dirección de Kali al monitor de cuarentena.

| Parámetro | Resultado |
|---|---|
| Sensor | IPS-DVWA-20252140 |
| Firma | HTTP.URI.SQL.Injection |
| Attack ID | 15621 |
| Acción registrada | dropped |
| IP en cuarentena | 10.21.40.10 |
| Origen de la cuarentena | IPS |
| Duración configurada | 5 minutos |

#### 4.1 Sensor IPS personalizado

![Sensor IPS personalizado](Evidencias/04-IPS-y-Cuarentena/01-IPS-Listado.png)

**Descripción:** Listado del sensor IPS-DVWA-20252140.

#### 4.2 Firma y acción de cuarentena

![Firma y acción de cuarentena](Evidencias/04-IPS-y-Cuarentena/02-IPS-Sensor-Cuarentena.png)

**Descripción:** Firma HTTP.URI.SQL.Injection con acción Quarantine por cinco minutos. Packet Logging aparece deshabilitado en esta captura.

#### 4.3 Acción de bloqueo IPS

![Acción de bloqueo IPS](Evidencias/04-IPS-y-Cuarentena/03-IPS-Log-Bloqueo.png)

**Descripción:** Registro con acción dropped, origen 10.21.40.10, servicio HTTP y política PUBLICACION-DVWA.

#### 4.4 Firma detectada por IPS

![Firma detectada por IPS](Evidencias/04-IPS-y-Cuarentena/04-IPS-Firma-Detectada.png)

**Descripción:** HTTP.URI.SQL.Injection, Attack ID 15621, perfil IPS-DVWA-20252140.

#### 4.5 Bloqueo de intrusión en el navegador

![Bloqueo de intrusión en el navegador](Evidencias/04-IPS-y-Cuarentena/05-IPS-Bloqueo-Navegador.png)

**Descripción:** FortiGate muestra el mensaje Blocked because of an intrusion attack.

#### 4.6 IP en cuarentena automática

![IP en cuarentena automática](Evidencias/04-IPS-y-Cuarentena/06-IPS-Cuarentena.png)

**Descripción:** El monitor Quarantine muestra la IP 10.21.40.10, origen IPS y 3 minutos y 55 segundos restantes.

---

## 5. Protección DoS (2 puntos)

La política DOS-DVWA-20252140 inspecciona el tráfico entrante por port3 dirigido al objeto ADDR-VIP-DVWA (10.21.40.67/32). Se habilitaron las anomalías tcp_syn_flood y tcp_port_scan en modo Block y con registro de eventos. Los umbrales se ajustaron al entorno de laboratorio.

| Anomalía | Umbral | Logging | Acción configurada | Attack ID | Acción registrada |
|---|---:|---|---|---|---|
| tcp_syn_flood | 200 | Habilitado | Block | 100663396 | clear_session |
| tcp_port_scan | 100 | Habilitado | Block | 100663398 | clear_session |

La prueba de escaneo controlado desde Kali y los registros de FortiGate documentan la detección de ambas clases de anomalía. Las capturas no establecen que se hayan ejecutado dos ataques independientes. La evidencia adicional muestra nuevos registros de anomalía después de repetir el escaneo.

#### 5.1 Objeto de destino DoS

![Objeto de destino DoS](Evidencias/05-Proteccion-DoS/01-Objetos-Direccion.png)

**Descripción:** Listado de objetos con ADDR-VIP-DVWA.

#### 5.2 Dirección protegida

![Dirección protegida](Evidencias/05-Proteccion-DoS/02-Destino-DoS.png)

**Descripción:** ADDR-VIP-DVWA corresponde a 10.21.40.67/32 y está asociado a port3.

#### 5.3 Política DoS IPv4

![Política DoS IPv4](Evidencias/05-Proteccion-DoS/03-Politica-DoS-Listado.png)

**Descripción:** Listado de DOS-DVWA-20252140.

#### 5.4 Alcance de la política

![Alcance de la política](Evidencias/05-Proteccion-DoS/04-Politica-DoS.png)

**Descripción:** Interfaz entrante Wan-ISP, origen all, destino ADDR-VIP-DVWA y servicio ALL para detección de anomalías; no constituye una regla de publicación.

#### 5.5 Umbrales de protección

![Umbrales de protección](Evidencias/05-Proteccion-DoS/05-Anomalias-L4.png)

**Descripción:** tcp_syn_flood con umbral 200 y tcp_port_scan con umbral 100; ambos con registro habilitado y acción Block.

#### 5.6 Anomalía SYN Flood

![Anomalía SYN Flood](Evidencias/05-Proteccion-DoS/06-SYN-Flood-Log.png)

**Descripción:** Detección tcp_syn_flood, Attack ID 100663396, amenaza crítica.

#### 5.7 Anomalía de escaneo de puertos

![Anomalía de escaneo de puertos](Evidencias/05-Proteccion-DoS/07-Port-Scan-Log.png)

**Descripción:** Detección tcp_port_scan, Attack ID 100663398, amenaza crítica.

#### 5.8 Mitigación SYN Flood

![Mitigación SYN Flood](Evidencias/05-Proteccion-DoS/08-SYN-Flood-Accion.png)

**Descripción:** Acción clear_session registrada por la política DoS IPv4.

#### 5.9 Mitigación Port Scan

![Mitigación Port Scan](Evidencias/05-Proteccion-DoS/09-Port-Scan-Accion.png)

**Descripción:** Acción clear_session registrada por la política DoS IPv4.

#### 5.10 Ejecución de la prueba desde Kali

![Ejecución de la prueba desde Kali](Evidencias/05-Proteccion-DoS/10-DoS-Ejecucion.png)

**Descripción:** Escaneo SYN de 1 000 puertos de la VIP: TCP/80 abierto, TCP/113 cerrado y 998 filtrados. La ejecución finalizó correctamente.

#### 5.11 Registros adicionales

![Registros adicionales](Evidencias/05-Proteccion-DoS/11-DoS-Registros-Adicionales.png)

**Descripción:** El listado muestra cuatro eventos de anomalía; el registro seleccionado identifica origen 10.21.40.10 y destino 10.21.40.67.

---

## 6. Documentación y archivos de configuración (1 punto)

| Archivo | Contenido |
|---|---|
| [Configuración FortiGate mediante GUI (PDF)](Configuracion%20FortiGate%20GUI/Configuracion_FortiGate_GUI.pdf) | Procedimiento y capturas de la configuración |
| [Configuración FortiGate](Scripts%20de%20Configuracion/FGT-20252140_7-0_0444_202612021654.conf.txt) | Copia de documentación depurada de contraseñas y material criptográfico; no destinada a restauración |
| [Configuración del router ISP](Scripts%20de%20Configuracion/Show%20running-config%20R1-ISP.txt) | Salida de show running-config |
| [Instalación y configuración de Ubuntu DVWA](Scripts%20de%20Configuracion/UBUNTU-SERVER-WEB-DVWA_Instalacion_Config.txt) | Documentación de comandos recuperados de la práctica |
| [Direccionamiento](Direccionamiento/README.md) | Subredes, interfaces, rutas y VIP |

La carpeta Evidencias contiene 46 capturas distribuidas según los cinco objetivos técnicos. El diagrama lógico anterior representa el direccionamiento empleado y la estación administrativa auxiliar.

## Resultados y observaciones

| Objetivo | Resultado documentado |
|---|---|
| Direccionamiento | Interfaces configuradas, hostnames de los equipos de red identificados y conectividad comprobada |
| Publicación | Servicio HTTP accesible mediante la VIP; ningún otro puerto TCP abierto en el escaneo |
| WAF | SQL Injection y XSS bloqueados con registros |
| IPS | Intrusión detectada y descartada; IP en cuarentena automática |
| DoS | Detección de SYN Flood y Port Scan con acciones de mitigación registradas |

Las capturas conservan los avisos de desincronización horaria de FortiGate y las marcas de tiempo originales. Los registros deben interpretarse teniendo en cuenta esa diferencia horaria. La versión publicada de la configuración se ha depurado; el respaldo original no se utiliza como documentación pública de restauración.

