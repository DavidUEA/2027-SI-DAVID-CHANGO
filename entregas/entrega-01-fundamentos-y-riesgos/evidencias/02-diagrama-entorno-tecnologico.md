# Evidencia 02 — Diagrama General del Entorno Tecnológico

> **AVISO OBLIGATORIO:** **Modelo académico, no representa la red real** del GAD Municipal del Cantón Huamboya. La topología lógica, segmentación VLAN y componentes internos son supuestos educativos diseñados para la Actividad **1.5** de la Guía de Prácticas #01, sin direcciones IP reales ni relevamiento técnico interno.

- **Archivo editable Draw.io:** [`02-diagrama-entorno-tecnologico.drawio`](./02-diagrama-entorno-tecnologico.drawio)
- **Procedencia de datos:** 🟣 Topología interna modelada académicamente · 🟢🟣 Servicios públicos integrados (`huamboya.gob.ec`, `Quipux`, `Global GAD`, `SIGAI`, `Webmail`).

---

## 1. Diagrama General en Mermaid (Modelo académico, no representa la red real)

```mermaid
flowchart TB
    TITLE["MODELO ACADÉMICO — NO REPRESENTA LA RED REAL<br/>Entorno Tecnológico Modelado: GAD Municipal del Cantón Huamboya"]

    subgraph EXT["ZONA EXTERNA / INTERNET Y SERVICIOS ESTATALES"]
        CIU["Ciudadanía y Usuarios Externos<br/>10.830 hab. (INEC 2022)<br/>Huamboya y Chiguaza"]
        INET(("INTERNET<br/>Enlace ISP Principal<br/>+ Respaldo Propuesto"))
        NUBE["Servicios Estatales / Nube<br/>• Sistema Quipux<br/>• Plataforma Gob.ec<br/>• Webmail Institucional"]
        CAMPO["Equipos de Campo<br/>Obras Públicas / Catastros<br/>[Propuesto: VPN + MDM]"]
    end

    subgraph PERIM["PERÍMETRO DE SEGURIDAD Y ZONA DMZ"]
        SIEM["Monitoreo / Logs Centralizado<br/>[Propuesto: SIEM / Wazuh]"]
        FW["Firewall Perimetral + WAF + VPN<br/>[Control Propuesto / Reforzado]<br/>ACL · IPS/IDS · TLS"]
        DMZ["ZONA DMZ — Aplicación Web Pública<br/>Portal huamboya.gob.ec + LOTAIP<br/>[HTTPS/HSTS · Parches CMS · WAF]"]
    end

    subgraph LAN["RED LAN INSTITUCIONAL MODELADA (~95 Usuarios Internos)"]
        CORE["Router / Switch Core Administrable<br/>[Propuesto: Segmentación VLAN + ACL + Port Security]"]

        V10["VLAN 10 — Gobernantes y Asesoría<br/>Alcaldía · Concejo · Secretaría · Procuraduría<br/>(~18 estaciones)"]
        V20["VLAN 20 — Financiero y Catastros<br/>Dirección Financiera · Planificación · Registro Propiedad<br/>(~28 estaciones | Alta Criticidad)"]
        V30["VLAN 30 — Operativo y Apoyo<br/>Obras Públicas · Desarrollo Social · Talento Humano · TIC<br/>(~49 estaciones)"]
        V50["VLAN 50 — Red Inalámbrica Wi-Fi (APs)<br/>• SSID Corporativo: WPA2/WPA3<br/>• SSID Invitados: Aislado de LAN<br/>• Sin WPS y cobertura controlada"]

        subgraph V40["VLAN 40 — Cuarto Técnico: Servidores y Base de Datos (Acceso Biométrico + UPS)"]
            APPS["Servidor de Aplicaciones<br/>Global GAD · SIGAI<br/>[RBAC por Dirección]"]
            AUTH["Servidor de Identidad<br/>Directorio (~95 usuarios)<br/>[Propuesto: MFA Obligatorio]"]
            DB[("Base de Datos Central<br/>Catastros · Financiero · LOPDP<br/>[Cifrado + Mínimo Privilegio]")]
            BKP["Respaldos 3-2-1<br/>Copia Local + Offline Inmutable<br/>[Pruebas Trimestrales]"]
        end
    end

    TITLE ~~~ EXT
    CIU <--> INET
    INET <--> NUBE
    INET <--> FW
    CAMPO <-. VPN .-> FW
    FW <--> DMZ
    FW -. Logs .-> SIEM
    FW <--> CORE
    CORE <--> V10
    CORE <--> V20
    CORE <--> V30
    CORE <-.-> V50
    CORE <--> V40
    APPS <--> DB
    AUTH <--> APPS
    DB -. Backup 3-2-1 .-> BKP
```

---

## 2. Descripción de Zonas y Controles Incorporados

| Zona / Segmento | Componentes Incluidos | Controles Existentes / Propuestos | Origen |
| :--- | :--- | :--- | :---: |
| **Zona Externa / Nube** | Ciudadanía (`10.830` hab.), Internet, `Quipux`, `Gob.ec`, `Webmail`, dispositivos de campo. | `HTTPS/TLS`, `SPF/DKIM/DMARC`, firma electrónica en `Quipux`, `VPN` y `MDM` cifrado para campo. | 🟢🟣 |
| **Perímetro y DMZ** | Firewall perimetral, `WAF`, `SIEM/Wazuh`, Portal `huamboya.gob.ec` (`LOTAIP`). | Reglas `ACL`, `IPS/IDS`, `HSTS`, parcheo mensual de CMS/plugins y alertas centralizadas. | 🟢🟣 |
| **LAN Segmentada (`VLAN 10–30`)** | Estaciones de trabajo (~95 usuarios) agrupadas por criticidad funcional. | Segmentación `VLAN`, `Port Security`, retiro de admin local, `EDR` y control de puertos `USB`. | 🟣 |
| **Cuarto Técnico (`VLAN 40`)** | Servidores (`Global GAD`, `SIGAI`, Identidad/Auth), Base de Datos Central y Respaldos. | Acceso físico biométrico/bitácora, `UPS`, `MFA`, `RBAC`, cifrado en reposo y backups **3-2-1** offline. | 🟣 |
| **Red Inalámbrica (`VLAN 50`)** | Puntos de acceso Wi-Fi para personal móvil y visitantes. | Separación estricta de SSID Corporativo (`WPA2/WPA3`) e Invitados aislado, sin `WPS`. | 🟣 |
