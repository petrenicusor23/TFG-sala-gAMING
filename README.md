# TFG – Diseño e implementación de la red LAN para una sala gaming orientada a eSports

**Repositorio:** https://github.com/petrenicusor23/TFG-sala-gAMING

**Alumno:** Petre Nicusor Marian  
**Ciclo:** SMR / ONLINE  
**Tutor:** Iker Iturbe  
**Centro:** thePower FP Oficial  

---

## Descripción del proyecto

Este proyecto consiste en el diseño y simulación de una red LAN para una sala gaming orientada a eSports con 10 puestos de juego, 6 equipos de administración y una red WiFi para invitados. La implementación se realiza íntegramente en **Cisco Packet Tracer**.

La red se segmenta en tres zonas mediante VLANs:

| VLAN | Nombre | Subred | Nº equipos |
|------|--------|--------|------------|
| 10 | GAMING | 192.168.10.0/24 | 10 PCs |
| 20 | ADMINS | 192.168.20.0/24 | 6 PCs |
| 30 | INVITADOS | 192.168.30.0/24 | 4 PCs + 1 portátil WiFi |

---

## Estructura del repositorio

```
TFG-sala-gAMING/
│
├── simulacion/
│   └── sala-gaming-esports.pkt     ← Archivo de simulación de Cisco Packet Tracer
│
├── configuraciones/
│   ├── RTR-PRINCIPAL-config.txt    ← Configuración CLI del router Cisco 2911
│   └── SW-CENTRAL-config.txt       ← Configuración CLI del switch Catalyst 2960-24T
│
├── capturas/
│   ├── topologia-logica.png        ← Captura de la topología lógica en Packet Tracer
│   ├── topologia-fisica.png        ← Captura de la distribución física de la sala
│   ├── armario-comunicaciones.png  ← Captura del rack con router y switch
│   ├── ping-zona-gaming.png        ← Resultados de ping desde PC-G01
│   └── ping-invitados-wifi.png     ← Resultados de ping desde LAP-I01
│
└── README.md                       ← Este archivo
```

---

## Cómo abrir la simulación

1. Instalar **Cisco Packet Tracer** (versión 8.x o superior).  
   Descarga gratuita en: https://skillsforall.com/course/getting-started-cisco-packet-tracer

2. Abrir el archivo `simulacion/sala-gaming-esports.pkt` desde Packet Tracer.

3. La simulación carga con todos los dispositivos configurados y las VLANs activas.

4. Para verificar la conectividad, ir a cualquier PC → Desktop → Command Prompt y ejecutar:
   ```
   ping 192.168.10.1   (gateway zona gaming)
   ping 192.168.20.1   (gateway zona admins)
   ping 192.168.30.1   (gateway zona invitados)
   ```

---

## Esquema de direccionamiento IP

| Dispositivo | Zona | IP | Máscara | Gateway |
|-------------|------|----|---------|---------|
| RTR-PRINCIPAL (Gi0/0.10) | Gaming | 192.168.10.1 | 255.255.255.0 | — |
| RTR-PRINCIPAL (Gi0/0.20) | Admins | 192.168.20.1 | 255.255.255.0 | — |
| RTR-PRINCIPAL (Gi0/0.30) | Invitados | 192.168.30.1 | 255.255.255.0 | — |
| PC-G01 a PC-G10 | Gaming | 192.168.10.2–11 | 255.255.255.0 | 192.168.10.1 |
| PC-A01 a PC-A06 | Admins | 192.168.20.2–7 | 255.255.255.0 | 192.168.20.1 |
| PC-B01 a PC-B04 | Invitados | 192.168.30.2–5 | 255.255.255.0 | 192.168.30.1 |
| LAP-I01 | Invitados (WiFi) | 192.168.30.6 | 255.255.255.0 | 192.168.30.1 |
| AP-INVITADOS | Invitados | 192.168.30.100 | 255.255.255.0 | 192.168.30.1 |

---

## Tecnologías utilizadas

- **Cisco Packet Tracer 8.2** — simulación de red
- **Router Cisco 2911** — enrutamiento inter-VLAN con subinterfaces 802.1Q
- **Switch Cisco Catalyst 2960-24T** — conmutación con VLANs y puerto trunk
- **IEEE 802.11** — conectividad WiFi zona invitados
- **Git / GitHub** — control de versiones del proyecto
