* **Enlace del Video Demostrativo:** [https://youtu.be/wwDALwn1VJY](https://youtu.be/wwDALwn1VJY)
# Implementación de VPN IPsec Site-to-Site con Tráfico Selectivo (Cisco IOS & FortiGate 7.0)

* **Estudiante:** Jaymel Alfonso Feliz Feliz
* **Matrícula:** 20240886
https://youtu.be/wwDALwn1VJY
---

## Índice

- [1. Propósito del Laboratorio](#1-propósito-del-laboratorio)
- [2. Topología de Red y Arquitectura](#2-topología-de-red-y-arquitectura)
- [3. Tabla de Direccionamiento IP](#3-tabla-de-direccionamiento-ip)
- [4. Diario de Configuración y Troubleshooting Operativo](#4-diario-de-configuración-y-troubleshooting-operativo)
- [5. Configuraciones Implementadas Paso a Paso](#5-configuraciones-implementadas-paso-paso)
- [6. Políticas de Seguridad (Firewall Policies)](#6-políticas-de-seguridad-firewall-policies)
- [7. Validación y Pruebas Analíticas](#7-validación-y-pruebas-analíticas)
- [8. Diagramas y Evidencias Visuales](#8-diagramas-y-evidencias-visuales)
- [9. Running Configurations Completas](#9-running-configurations-completas)
- [10. Scripts y Archivos Utilizados](#10-scripts-y-archivos-utilizados)
- [11. Conclusión](#11-conclusión)

---

## 1. Propósito del Laboratorio

El objetivo de esta práctica es diseñar, implementar y validar una infraestructura empresarial híbrida en GNS3 que interconecta una sucursal remota basada en equipamiento **Cisco IOS** con una sede central protegida por un firewall de próxima generación **FortiGate (FortiOS 7.0.9)**, administrado íntegramente mediante su interfaz gráfica web (GUI).

Específicamente, el laboratorio demuestra:
* Segmentación de red en sucursal mediante **VLAN 30** y **VLAN 40** utilizando *Router-on-a-Stick*, asignación dinámica por DHCP y traducción de direcciones (NAT Overload) hacia Internet.
* Establecimiento de un túnel **VPN IPsec Site-to-Site (IKEv1)** entre el router de borde de la sucursal y el FortiGate con exención de NAT (*NAT Exemption*) para el tráfico cifrado.
* Aplicación de **tráfico selectivo** mediante listas de control de acceso criptográficas (Crypto ACLs), rutas estáticas y políticas de firewall, permitiendo únicamente a la **VLAN 30** consumir los servicios **Web (HTTP)** y **SSH** alojados en la sede central, mientras la **VLAN 40** queda restringida exclusivamente a navegación por Internet.
* Verificación de tolerancia a fallos, ocultamiento de saltos mediante `traceroute` y auditoría de eventos a través de los registros nativos de FortiGate.

---

## 2. Topología de Red y Arquitectura

La arquitectura se divide en tres dominios operativos:
1. **Sucursal (`R-Sucursal-20240886` y `SW-20240886`):** Switch Capa 2 con puertos de acceso asignados a VLAN 30 (`Gi0/1`) y VLAN 40 (`Gi0/2`), conectado mediante enlace troncal IEEE 802.1Q (`Gi0/0`) a la interfaz `FastEthernet1/0` del router de sucursal.
2. **Núcleo ISP (`R-ISP-20240886` y `NAT1`):** Simula el proveedor de servicios enrutando los segmentos WAN públicos (`200.8.86.0/30` y `200.8.86.4/30`) y proveyendo salida real a Internet mediante NAT Overload hacia la nube `NAT1`.
3. **Sede Central (`FGT-20240886` y `SRV-Web-SSH-20240886`):** Firewall FortiGate 7.0.9 con interfaz WAN en `port1`, red interna protegida en `port2` (`172.16.86.0/24`) y interfaz de gestión GUI en `port3` (`10.255.10.0/24`). En `port2` reside un servidor Ubuntu 24.10 ejecutando Nginx (puerto 80) y OpenSSH Server (puerto 22).

<img width="691" height="745" alt="imagen" src="https://github.com/user-attachments/assets/ea513c26-fc3b-47b5-9de9-d752560128de" />

---

## 3. Tabla de Direccionamiento IP

El esquema de direccionamiento está derivado directamente de los últimos dígitos de la matrícula **20240886** (utilizando los valores **`8`** y **`86`** en los octetos principales de cada subred):

| Dispositivo | Interfaz | Dirección IP / Máscara | VLAN / Zona | Gateway / Rol |
| :--- | :--- | :--- | :--- | :--- |
| **NAT1 (Internet)** | `nat0` | `192.168.184.0/24` (GNS3 VM) | Externa | Proveedor de salida a Internet |
| **R-ISP-20240886** | `FastEthernet0/0` | `192.168.184.139/24` (DHCP) | WAN / Internet | Enlace hacia nube `NAT1` |
| **R-ISP-20240886** | `FastEthernet1/0` | `200.8.86.5/30` | WAN Sede Central | Gateway WAN de `FGT-20240886` |
| **R-ISP-20240886** | `FastEthernet1/1` | `200.8.86.1/30` | WAN Sucursal | Gateway WAN de `R-Sucursal-20240886` |
| **R-Sucursal-20240886** | `FastEthernet0/0` | `200.8.86.2/30` | WAN / Outside | Hacia ISP (`200.8.86.1`) / Peer VPN |
| **R-Sucursal-20240886** | `FastEthernet1/0.30` | `10.8.30.1/24` | VLAN 30 (Inside) | Gateway VLAN 30 (Con acceso VPN) |
| **R-Sucursal-20240886** | `FastEthernet1/0.40` | `10.8.40.1/24` | VLAN 40 (Inside) | Gateway VLAN 40 (Solo Internet) |
| **SW-20240886** | `GigabitEthernet0/0` | Capa 2 (802.1Q Trunk) | VLANs 30, 40 | Enlace troncal hacia `R-Sucursal` |
| **SW-20240886** | `GigabitEthernet0/1` | Capa 2 (Access) | VLAN 30 | Puerto de acceso para `PC1` / `webterm-1` |
| **SW-20240886** | `GigabitEthernet0/2` | Capa 2 (Access) | VLAN 40 | Puerto de acceso para `PC2` |
| **PC1 / Cliente VLAN 30** | `eth0` | `10.8.30.10/24` (DHCP) | VLAN 30 | Gateway: `10.8.30.1` / DNS: `8.8.8.8` |
| **PC2 (VLAN 40)** | `eth0` | `10.8.40.10/24` (DHCP) | VLAN 40 | Gateway: `10.8.40.1` / DNS: `8.8.8.8` |
| **FGT-20240886** | `port1` | `200.8.86.6/30` | WAN | Gateway: `200.8.86.5` / Peer VPN |
| **FGT-20240886** | `port2` | `172.16.86.1/24` | LAN Sede Central | Gateway del servidor Web y SSH |
| **FGT-20240886** | `port3` | `10.255.10.1/24` | Gestión GUI | Acceso administrativo web (`webterm-1`) |
| **SRV-Web-SSH-20240886** | `eth0` | `172.16.86.10/24` | LAN Sede Central | Gateway: `172.16.86.1` (HTTP:80, SSH:22) |

---

## 4. Diario de Configuración y Troubleshooting Operativo

Durante el despliegue y validación del entorno se resolvieron cuatro incidencias técnicas clave:

1. **Acceso a la interfaz gráfica (GUI) del FortiGate en entorno GNS3 VM:**
   * *Problema:* Al ejecutar GNS3 sobre una máquina virtual dedicada, el segmento `192.168.184.0/24` de `NAT1` no poseía enrutamiento directo desde el navegador del sistema anfitrión.
   * *Solución:* Se habilitó un puerto de administración dedicada (`port3`) conectado a un contenedor `webterm-1` dentro del mismo lienzo de GNS3, permitiendo gestionar el FortiGate íntegramente por navegador web sin dependencias externas.
2. **Solapamiento de subred con interfaz `fortilink` en FortiOS 7.0:**
   * *Problema:* Al intentar asignar `10.255.1.1/24` en `port3`, FortiOS arrojó el error `Subnets overlap between 'port3' with primary IP of 'fortilink'`.
   * *Solución:* Se reasignó el segmento de gestión a `10.255.10.0/24` (`10.255.10.1` en `port3` y `10.255.10.2` en `webterm-1`).
3. **Alineación criptográfica de Fase 1 y Fase 2 en licencia de evaluación FortiGate:**
   * *Problema:* La imagen de evaluación de FortiOS 7.0.9 restringe los algoritmos de cifrado IPsec disponibles en GUI únicamente a **DES**, provocando que la negociación inicial con Cisco IOS (`AES-256`) quedara detenida en estado `MM_NO_STATE`.
   * *Solución:* Se homologaron ambas propuestas (Fase 1 IKEv1 y Fase 2 IPsec) en la GUI del FortiGate y en la CLI de `R-Sucursal-20240886` utilizando **DES**, **SHA1** y **Diffie-Hellman Grupo 2** (sin PFS en Fase 2), logrando la transición inmediata a `QM_IDLE` / `ACTIVE`.
4. **Repositorios EOL y autenticación SSH en Ubuntu 24.10 (`oracular`):**
   * *Problema:* Al instalar Nginx y OpenSSH Server en el nodo Ubuntu Cloud Guest, `apt update` falló porque la versión `oracular` migró sus paquetes a `old-releases.ubuntu.com`, y la imagen traía deshabilitada la autenticación por contraseña en `sshd`.
   * *Solución:* Se actualizaron las fuentes hacia `old-releases.ubuntu.com`, se instalaron `nginx` y `openssh-server`, y se habilitó `PasswordAuthentication yes` en `/etc/ssh/sshd_config` para permitir conexiones remotas desde la VLAN 30.

---

## 5. Configuraciones Implementadas Paso a Paso

### 5.1. Router ISP (`R-ISP-20240886`)
* Asignación dinámica de IP en `FastEthernet0/0` (`ip nat outside`) y direccionamiento punto a punto `/30` en `FastEthernet1/0` (`200.8.86.5`) y `FastEthernet1/1` (`200.8.86.1`) como interfaces `ip nat inside`.
* Configuración de NAT Overload (`access-list 10 permit 200.8.86.0 0.0.0.255`) para otorgar salida a Internet a ambas sedes.

### 5.2. Switch Sucursal (`SW-20240886`)
* Creación de `VLAN 30` (`VLAN30_VPN_SEDE`) y `VLAN 40` (`VLAN40_SOLO_INTERNET`).
* Configuración de `GigabitEthernet0/0` en modo `trunk` con encapsulación `dot1q` permitiendo únicamente las VLANs `30,40`.
* Asignación de `GigabitEthernet0/1` en modo `access` para VLAN 30 y `GigabitEthernet0/2` en modo `access` para VLAN 40 con `spanning-tree portfast`.

### 5.3. Router Sucursal (`R-Sucursal-20240886`)
* **Router-on-a-Stick y DHCP:** Subinterfaces `FastEthernet1/0.30` (`10.8.30.1/24`) y `FastEthernet1/0.40` (`10.8.40.1/24`) respaldadas por dos pools DHCP (`POOL_VLAN30` y `POOL_VLAN40`) excluyendo las primeras 9 direcciones.
* **NAT Exemption:** Lista extendida `ACL_NAT_EXEMPT` con regla `deny ip 10.8.30.0 0.0.0.255 172.16.86.0 0.0.0.255` antes de permitir el tráfico hacia Internet (`permit ip 10.8.30.0 0.0.0.255 any` y `permit ip 10.8.40.0 0.0.0.255 any`), evitando que los paquetes destinados a la sede central sean traducidos antes de entrar al túnel.
* **Túnel IPsec y Tráfico Selectivo:** Política ISAKMP 10 (`encr des`, `hash sha`, `group 2`, `pre-share`), *transform-set* `TS_SEDE` (`esp-des esp-sha-hmac`), y `ACL_VPN_TRAFICO` permitiendo exclusivamente `10.8.30.0/24` hacia `172.16.86.0/24` vinculada al `crypto map CMAP_SEDE` en `FastEthernet0/0`.

### 5.4. Firewall Sede Central (`FGT-20240886` - Vía GUI)
* **Objetos de Red (*Policy & Objects > Addresses*):** `LAN_Sucursal_VLAN30` (`10.8.30.0/24`) y `LAN_Sede_Central` (`172.16.86.0/24`).
* **Túnel IPsec (*VPN > IPsec Tunnels*):** Túnel personalizado `VPN_Sucursal_20240886` apuntando al gateway remoto `200.8.86.2` por `port1`, con llave precompartida, Fase 1 y Fase 2 en `DES / SHA1` (DH Grupo 2) y selectores `Local: 172.16.86.0/24` $\leftrightarrow$ `Remote: 10.8.30.0/24`.
* **Enrutamiento Estático (*Network > Static Routes*):** Ruta destino `10.8.30.0/24` apuntando a la interfaz virtual `VPN_Sucursal_20240886` (sin ruta para `10.8.40.0/24`).

---

## 6. Políticas de Seguridad (Firewall Policies)

Configuradas íntegramente desde **Policy & Objects > Firewall Policy** en la interfaz gráfica del FortiGate:

| Nombre de Política | Interfaz Entrada | Interfaz Salida | Origen | Destino | Servicio | Acción | NAT | Logging |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`VPN_In_VLAN30_to_SRV`** | `VPN_Sucursal_20240886` | `port2` | `LAN_Sucursal_VLAN30` (`10.8.30.0/24`) | `LAN_Sede_Central` (`172.16.86.0/24`) | `ALL` (ICMP, HTTP, SSH) | `ACCEPT` | **Disabled** | All Sessions |
| **`VPN_Out_SRV_to_VLAN30`** | `port2` | `VPN_Sucursal_20240886` | `LAN_Sede_Central` (`172.16.86.0/24`) | `LAN_Sucursal_VLAN30` (`10.8.30.0/24`) | `ALL` | `ACCEPT` | **Disabled** | All Sessions |
| **`Implicit Deny` (Default)** | `any` | `any` | `all` | `all` | `ALL` | `DENY` | Disabled | Enabled |

---

## 7. Validación y Pruebas Analíticas

| Requisito | Prueba Ejecutada | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- |
| **Req. 2 - Conectividad Base** | `ping` entre enlaces WAN (`200.8.86.1` $\leftrightarrow$ `.2` y `.5` $\leftrightarrow$ `.6`) | 100% de paquetes recibidos (`!!!!!`) | Cumplido |
| **Req. 3 - LAN, DHCP y NAT** | `ip dhcp` y `ping 8.8.8.8` desde VLAN 30 y VLAN 40 + `show ip nat translations` | Ambas VLAN obtienen IP dinámica y navegan a Internet | Cumplido |
| **Req. 4 - Asociaciones IPsec** | `show crypto isakmp sa` / `show crypto ipsec sa` en `R2` y estado en GUI FortiGate | Estado `QM_IDLE` / `ACTIVE`, contadores `encaps`/`decrypt` > 0 y flecha verde **Up** | Cumplido |
| **Req. 5 - Tráfico Selectivo (V30)** | `ping`, `curl http://172.16.86.10` y `ssh ubuntu@172.16.86.10` desde VLAN 30 | Respuesta ICMP, carga de página HTML y acceso a consola SSH | Cumplido |
| **Req. 5 - Tráfico Selectivo (V40)** | `ping 172.16.86.10` desde `PC2` (`10.8.40.10`) | `Timeout` (el tráfico no entra al túnel y es descartado en el ISP) | Cumplido |
| **Req. 6 - Traceroute Túnel** | `traceroute -n 172.16.86.10` desde VLAN 30 | Saltos: `10.8.30.1` $\rightarrow$ `172.16.86.1` $\rightarrow$ `172.16.86.10` (ISP oculto) | Cumplido |
| **Req. 6 - Caída, Recuperación y Logs** | `Bring Down` / `Bring Up` en GUI FortiGate con ping continuo + revisión de `Log & Report` | Pérdida inmediata al bajar túnel, restablecimiento automático y registros visibles | Cumplido |

---

## 8. Diagramas y Evidencias Visuales

### 8.1. Salida a Internet y Traducciones NAT (Requisito 3)
![DHCP y Ping a Internet desde VLAN 30 y VLAN 40](images/02-dhcp-internet-vlans.png)
![Tabla de Traducciones NAT en R-Sucursal](images/03-nat-translations-r2.png)

### 8.2. Asociaciones de Seguridad IPsec en Ambos Extremos (Requisito 4)
![Asociaciones de Seguridad ISAKMP e IPsec y Estado en GUI FortiGate](images/04-ipsec-sa-r2-fortigate.png)

### 8.3. Tráfico Selectivo: Acceso VLAN 30 (Web/SSH) vs. Bloqueo VLAN 40 (Requisito 5)
![Acceso Web HTTP y SSH exitoso desde VLAN 30](images/05-trafico-selectivo-vlan30-web-ssh.png)
![Bloqueo de tráfico hacia la Sede Central desde VLAN 40](images/06-trafico-selectivo-vlan40-bloqueo.png)

### 8.4. Traceroute, Caída/Recuperación del Túnel y Logs en FortiGate (Requisito 6)
![Traceroute encapsulado por el túnel IPsec](images/07-traceroute-tunel.png)
![Prueba de caída (Bring Down) y recuperación (Bring Up) con ping continuo](images/08-caida-recuperacion-tunel.png)
![Registros de Forward Traffic y VPN Events en GUI FortiGate](images/09-logs-fortigate-traffic-vpn.png)

---

## 9. Running Configurations Completas

Los respaldos íntegros de configuración de cada dispositivo de red se encuentran alojados en el directorio [`configs/`](configs/):

* **Router ISP:** [`configs/R-ISP-20240886.txt`](configs/R-ISP-20240886.txt)
* **Router Sucursal:** [`configs/R-Sucursal-20240886.txt`](configs/R-Sucursal-20240886.txt)
* **Switch Sucursal:** [`configs/SW-20240886.txt`](configs/SW-20240886.txt)
* **Firewall FortiGate 7.0.9 (Backup GUI):** [`configs/FGT-20240886.conf`](configs/FGT-20240886.conf)

---

## 10. Scripts y Archivos Utilizados

* **Script de aprovisionamiento del servidor Ubuntu (`SRV-Web-SSH-20240886`):** [`scripts/setup-srv-web-ssh.sh`](scripts/setup-srv-web-ssh.sh) — Automatiza el cambio de hostname, redirección de repositorios a `old-releases.ubuntu.com`, instalación de Nginx y OpenSSH Server, creación del portal HTML de verificación y habilitación de autenticación SSH.

---

## 11. Conclusión

La implementación demuestra cómo integrar soluciones de enrutamiento tradicional Cisco IOS con seguridad perimetral FortiGate mediante estándares abiertos IPsec. La combinación de **NAT Exemption** en el extremo de la sucursal y **políticas sin NAT** en el firewall central garantiza la preservación de las direcciones IP privadas de origen, permitiendo aplicar controles granulares por subred (VLAN 30 autorizada frente a VLAN 40 aislada) y mantener una trazabilidad completa de sesiones y eventos criptográficos desde la consola administrativa de FortiOS.
