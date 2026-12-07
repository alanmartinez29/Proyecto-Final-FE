# Proyecto-Final-FE
En este apartado comparto tanto los Running-Config como los scripts utilizados para la elaboracion de este proyecto.

# Infraestructura de red empresarial redundante (Cisco Packet Tracer)

Diseño e implementación de una topología de red campus multicapa con alta disponibilidad, segmentación por VLANs, enrutamiento inter-VLAN, servicios DHCP centralizados, administración inalámbrica mediante WLC y endurecimiento de capa 2.

* **Autor:** Alan Martínez (2026-0016)
* **Institución:** Instituto Tecnológico de Las Américas (ITLA) — TI-202

---

## Arquitectura y tecnologías implementadas

* **Alta disponibilidad y redundancia:** HSRP v2 activo/standby entre R1 y R2 para las subredes académicas (`VLAN 30` y `VLAN 50`), combinado con rutas estáticas flotantes (distancia administrativa 5) en el router principal `R3-DHCP`.
* **Agregación de enlaces:** EtherChannel LACP activo (`Port-channel 1` entre SW1 y SW2; `Port-channel 2` entre SMC1 y SW3).
* **Conmutación multicapa y VTP:** Switch Layer 3 (`SMC1`) actuando como núcleo de distribución para las VLANs corporativas y servidor VTP v2 en el dominio `ITLA`, junto con dominio VTP independiente (`ITLA1`) en el bloque académico (`SW1` y `SW2`).
* **Servicios DHCP centralizados:** Pools DHCPv4 en `R3-DHCP` con retransmisión mediante `ip helper-address` desde las SVI de `SMC1` y las subinterfaces de `R1`/`R2`.
* **Red inalámbrica (WLAN):** Controlador inalámbrico `WLC-3504` gestionando los puntos de acceso `AP-BIBLIOTECA` y `AP-LOBBY` en la `VLAN 6`.
* **Seguridad de acceso:** Port Security con aprendizaje `sticky` (máximo 2 direcciones MAC y violación `shutdown`), PortFast, BPDU Guard en puertos de acceso, desactivación de DTP (`switchport nonegotiate`), asignación de puertos sin uso a VLANs nativas dedicadas (`VLAN 7` y `VLAN 999`) y acceso remoto por SSHv2 en `SMC1`.

---

## Plan de direccionamiento IP y VLANs

| VLAN | Nombre | Subred | Máscara | Gateway / VIP HSRP | Dispositivo de capa 3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2** | SERVIDORES | `100.16.74.128/25` | `255.255.255.128` | `100.16.74.129` | SMC1 (`Vlan2`) |
| **3** | EMPLEADOS | `100.16.74.0/25` | `255.255.255.128` | `100.16.74.1` | SMC1 (`Vlan3`) |
| **4** | FINANZAS | `100.16.75.0/27` | `255.255.255.224` | `100.16.75.1` | SMC1 (`Vlan4`) |
| **5** | TI | `100.16.75.64/27` | `255.255.255.224` | `100.16.75.65` | SMC1 (`Vlan5`) |
| **6** | WIFI | `100.16.72.0/23` | `255.255.254.0` | `100.16.72.1` | SMC1 (`Vlan6`) |
| **7** | NATIVA (Corp) | — | — | — | Troncal / Puertos sin uso |
| **30** | DOCENTES/ESTUDIANTES | `100.16.64.0/21` | `255.255.248.0` | `100.16.64.1` (HSRP 30) | R1 (`.2`) / R2 (`.3` Activo) |
| **50** | ACADEMICOS | `100.16.75.32/27` | `255.255.255.224` | `100.16.75.33` (HSRP 50) | R1 (`.34`) / R2 (`.35` Activo) |
| **999** | ADMIN/NATIVA (Acad) | — | — | — | Troncal / Puertos sin uso |

### Enlaces punto a punto (WAN / Core)

| Enlace | Subred | Máscara | Interfaz A | Interfaz B |
| :--- | :--- | :--- | :--- | :--- |
| R3-DHCP ↔ ISP | `209.165.200.224/30` | `255.255.255.252` | R3 `g0/3/0` (`.225`) | ISP `g0/0/0` (`.226`) |
| R3-DHCP ↔ SMC1 | `100.16.75.96/30` | `255.255.255.252` | R3 `g0/2/0` (`.97`) | SMC1 `g1/1/1` (`.98`) |
| R3-DHCP ↔ R1 | `100.16.75.100/30` | `255.255.255.252` | R3 `g0/0/0` (`.101`) | R1 `g0/0/0` (`.102`) |
| R3-DHCP ↔ R2 | `100.16.75.104/30` | `255.255.255.252` | R3 `g0/1/0` (`.105`) | R2 `g0/1/0` (`.106`) |

---

## Estructura del repositorio

* `topology/`: Archivo fuente de Cisco Packet Tracer (`.pkt`).
* `configs/routers/`: Scripts de configuración CLI para `R1`, `R2` y `R3-DHCP`.
* `configs/switches/`: Scripts de configuración CLI para `SMC1`, `SW1`, `SW2`, `SW3` y `SW4`.
