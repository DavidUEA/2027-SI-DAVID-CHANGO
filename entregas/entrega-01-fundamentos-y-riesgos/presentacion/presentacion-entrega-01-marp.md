---
marp: true
theme: default
size: 16:9
paginate: true
header: "UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entrega 01"
footer: "GAD Municipal del Cantón Huamboya — Opción C (Datos públicos + Modelo académico)"
style: |
  section {
    background-color: #121721;
    color: #F1F5F9;
    font-family: 'Segoe UI', system-ui, Arial, sans-serif;
    padding: 52px 58px;
    font-size: 21px;
    line-height: 1.45;
  }
  section.lead {
    background: linear-gradient(135deg, #0D1420 0%, #13253C 62%, #0E343B 100%);
    justify-content: center;
  }
  h1 {
    color: #FFFFFF;
    font-size: 40px;
    margin-bottom: 12px;
    border-bottom: 2px solid #2DD4BF;
    padding-bottom: 10px;
  }
  h2 {
    color: #38BDF8;
    font-size: 29px;
    margin-top: 0;
    margin-bottom: 14px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.16);
    padding-bottom: 8px;
  }
  h3 {
    color: #2DD4BF;
    font-size: 20px;
    margin: 8px 0 6px;
  }
  code {
    background: rgba(56, 189, 248, 0.15);
    color: #7DD3FC;
    padding: 2px 6px;
    border-radius: 4px;
    font-size: 0.88em;
  }
  blockquote {
    border-left: 4px solid #F59E0B;
    background: rgba(245, 158, 11, 0.12);
    color: #FDE68A;
    padding: 10px 16px;
    margin: 12px 0;
    font-size: 17px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 15.5px;
    margin: 10px 0;
    border-left: 3px solid #38BDF8;
  }
  th {
    background: rgba(255, 255, 255, 0.06);
    color: #FFFFFF;
    padding: 8px 11px;
    border-bottom: 2px solid rgba(255, 255, 255, 0.24);
    border-right: 1px solid rgba(255, 255, 255, 0.10);
    text-align: left;
  }
  td {
    padding: 7px 11px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.11);
    border-right: 1px solid rgba(255, 255, 255, 0.08);
    vertical-align: top;
  }
  th:last-child, td:last-child { border-right: none; }
  tr:nth-child(even) td { background: rgba(255, 255, 255, 0.025); }
  header, footer {
    color: #94A3B8;
    font-size: 12.5px;
  }
---

<!-- _class: lead -->

# Esquema Integral de Seguridad Informática
### Avance Incremental #01 — Fundamentos, Estándares y Gestión de Riesgos

**Entidad de estudio (Opción C):** GAD Municipal del Cantón Huamboya (Morona Santiago, Ecuador)  
**Portal público de referencia:** `https://www.huamboya.gob.ec/`  
**Estudiante:** David Chango · Ingeniería en Telecomunicaciones e Informática (UEA)

> **Alcance de la Entrega 01:** Secciones 1, 2 y 3 de la Guía de Prácticas #01 (`12` activos CID · `10` controles · Matriz `5×5` de `12` riesgos).

---

## 2. Procedencia de Datos y Aviso Ético (Opción C)

| Etiqueta | Categoría | Uso en este Proyecto |
| :---: | :--- | :--- |
| 🟢 | **Dato público oficial** | Extraído de `huamboya.gob.ec` (`LOTAIP` Art. 19 y 24) y Censo `INEC 2022`. |
| 🟣 | **Modelado académicamente** | Topología lógica, VLANs, servidores y `~95` usuarios internos estimados. |
| 🟢🟣 | **Híbrido** | Sistemas publicados (`Global GAD`, `SIGAI`, `Quipux`, `Webmail`) con valoración modelada. |
| ⚪ | **Referencia normativa** | Estándares vigentes (`ISO 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8.1`, `EGSI v3.0`, `LOPDP`). |

> **Aviso de transparencia y ética:** Los datos públicos provienen únicamente de fuentes abiertas oficiales; **la infraestructura interna es un modelo académico y no representa la red real**. No se realizaron escaneos ni pruebas sobre sistemas reales ni se incluyen datos personales, contraseñas o IPs reales.

---

## 3. Caracterización del GAD Municipal de Huamboya (1.1 – 1.2)

| Dimensión | Contexto Institucional | Origen |
| :--- | :--- | :---: |
| **Ubicación y alcance** | Calle 16 de Octubre (frente al Parque Central), Huamboya, Morona Santiago. Parroquias **Huamboya** (urbana) y **Chiguaza** (rural). | 🟢 |
| **Población atendida** | **10.830 habitantes** (`1.312` urbana y `9.518` rural — Censo INEC 2022) y `~95` servidores públicos internos modelados. | 🟢🟣 |
| **Estructura orgánica** | Concejo Municipal, Alcaldía, Procuraduría, Planificación/Catastros, Obras Públicas, Desarrollo Social, Financiero, Administrativo (TIC), Talento Humano, Secretaría, Tránsito y Registro de la Propiedad. | 🟢 |
| **Sistemas principales** | Portal `huamboya.gob.ec` (`LOTAIP`/`gob.ec`), **Global GAD**, **SIGAI**, **Quipux** y **Webmail** institucional. | 🟢 |

---

## 4. Inventario y Clasificación de Activos CID (1.3 – 1.4)

| ID | Activo de Información | C | I | D | Criticidad | Origen |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **ACT-01 / 05** | Base de Datos Central y Aplicativos `Global GAD` / `SIGAI` | 4 | 4 | 4 | **Crítico (4,00)** | 🟢🟣 |
| **ACT-02 / 12** | Datos personales (`LOPDP`), Nómina, Respaldos y Actas | 4 | 4 | 3–4 | **Crítico (3,67–4,00)** | 🟢🟣 |
| **ACT-03 / 07** | Servidor de Identidad/Auth y Servidores Institucionales | 4 | 4 | 4 | **Crítico (4,00)** | 🟣 |
| **ACT-06 / 08** | `Quipux` / `Webmail` (nube) y Red LAN Institucional | 3–4 | 4 | 4 | **Crítico (3,67–4,00)** | 🟢🟣 / 🟣 |
| **ACT-04 / 09 / 10** | Portal `huamboya.gob.ec`, Red Wi-Fi y Estaciones (~95 PCs) | 1–3 | 3–4 | 3–4 | **Alto (3,00)** | 🟢 / 🟣 |
| **ACT-11** | Dispositivos móviles y GPS de campo (Huamboya/Chiguaza) | 3 | 3 | 2 | **Medio (2,67)** | 🟣 |

**Resumen CID (`12` activos):** **8 Críticos (`66,7 %`)** · **3 Altos (`25,0 %`)** · **1 Medio (`8,3 %`)** · **0 Bajos (`0,0 %`)**.

---

## 5. Entorno Tecnológico — Modelo Académico (1.5)

> **AVISO:** **Modelo académico, no representa la red real** (sin direcciones IP reales · editable en `evidencias/02-diagrama-entorno-tecnologico.drawio`).

| Zona / Segmento | Componentes Modelados | Controles Clave Propuestos |
| :--- | :--- | :--- |
| **Externa / Nube** | Ciudadanía (`10.830` hab.), Internet, `Quipux`, `Gob.ec`, `Webmail`, móviles de campo | `HTTPS/TLS`, `SPF/DKIM/DMARC`, `VPN` y `MDM` cifrado |
| **Perímetro / DMZ** | Firewall Perimetral + `WAF` + `SIEM/Wazuh` + Portal `huamboya.gob.ec` (`LOTAIP`) | Reglas `ACL`, `IPS/IDS`, `HSTS`, parches mensuales CMS |
| **LAN (`VLAN 10–30`)** | Gobernantes (~18), Financiero/Catastros (~28), Operativo/Apoyo (~49) | Segmentación `VLAN`, `Port Security`, `EDR`, sin admin local, bloqueo `USB` |
| **Cuarto Técnico (`VLAN 40`)** | Servidores `Global GAD`/`SIGAI`, Identidad, Base de Datos Central, Backups | Acceso biométrico, `UPS`, `MFA`, `RBAC`, cifrado y **backups 3-2-1** offline |
| **Wi-Fi (`VLAN 50`)** | SSID Corporativo + SSID Invitados en atención ciudadana | `WPA2/WPA3`, invitados aislado de LAN y `WPS` deshabilitado |

---

## 6. Fundamentos y Alineación Multi-Estándar (2.1 – 2.2)

Los 8 pilares aplicados al GAD (*Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad*) convergen con 6 referentes vigentes (`2022–2024`):

| Estándar / Normativa | Códigos / Componentes Reales Aplicados | Aporte al GAD Huamboya |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusulas `4–10` y `Anexo A` | Gobernanza del SGSI basado en riesgos y mejora continua. |
| **ISO/IEC 27002:2022** | `5.15`, `5.17`, `5.34`, `6.3`, `7.1`, `7.11`, `8.2`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.22`, `8.24` | Catálogo detallado de controles físicos, organizacionales y técnicos. |
| **NIST CSF 2.0 (2024)** | `GV.OC`, `ID.AM`, `ID.RA`, `PR.AA`, `PR.DS`, `PR.IR`, `DE.CM`, `RC.RP` | Seis funciones prácticas para priorizar seguridad municipal. |
| **CIS Controls v8.1 (2024)** | `CIS 1–14` (`CIS 3` Datos, `5–6` Cuentas/MFA, `7` Parches, `10` Malware, `11` Backups, `12–13` Red) | Controles técnicos concretos y verificables (`IG1`/`IG2`). |
| **EGSI v3.0 / LOPDP (EC)** | Acuerdo `MINTEL-2024-0003` · Decreto `904` (`LOPDP` Art. 38) | Cumplimiento estatal obligatorio y protección de datos ciudadanos. |

---

## 7. Diez Controles Físicos y Lógicos Justificados (2.3 – 2.4)

| ID | Control Seleccionado | Referencia (`ISO 27002` / `CIS v8`) | Riesgo Principal Mitigado |
| :---: | :--- | :--- | :--- |
| **CTRL-01 / 02** | Acceso biométrico/bitácora al cuarto técnico + `UPS` y control ambiental | `7.1`, `7.11` · `CIS 1, 12` | `R-10` Fallas eléctricas / físico |
| **CTRL-03** | **Respaldos esquema `3-2-1` cifrados e inmutables (copia offline)** | `8.13`, `5.30` · `CIS 11` | **`R-01` Ransomware (NR=20)** |
| **CTRL-04 / 05** | Antivirus/`EDR` corporativo centralizado + parcheo mensual (SO/CMS/BD) | `8.7`, `8.8` · `CIS 7, 10` | `R-01`, `R-06`, `R-09` |
| **CTRL-06** | Política de contraseñas `≥ 12` car. y **`MFA` obligatorio** (`Webmail`/VPN/Admin) | `5.17`, `8.5` · `CIS 5, 6` | **`R-02` Phishing (NR=20)** |
| **CTRL-07** | `RBAC` mínimo privilegio, bajas con Talento Humano, sin admin local, bloqueo `USB` | `5.15`, `6.3`, `8.1`, `8.2` · `CIS 4, 6, 14` | `R-03`, `R-04`, `R-08`, `R-09` |
| **CTRL-08 / 09** | Logs centralizados (`Wazuh`) + Segmentación `VLAN`/`ACL`/`DMZ`/Wi-Fi aislado | `8.15`, `8.20`, `8.22` · `CIS 8, 12, 13` | `R-05`, `R-07`, `R-12` |
| **CTRL-10** | Cifrado en tránsito (`HTTPS/HSTS`, `SPF/DKIM/DMARC`) y en reposo (`BD`/`MDM`) | `8.24`, `5.34` · `CIS 3, 9` | `R-03`, `R-04`, `R-11` |

---

## 8. Matriz de Riesgos 5×5 y Mapa de Calor (3.1 – 3.3)

Se evaluaron **11 amenazas**, **7 perfiles de atacantes** y **12 riesgos** ($\text{NR} = P \times I$):

| Probabilidad \ Impacto | 1 (Muy Bajo) | 2 (Bajo) | 3 (Medio) | 4 (Alto) | 5 (Muy Alto) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 — Muy Alta** | 5 | 10 | 15 | 🔴 **20: `R-02`** | 25 |
| **4 — Alta** | 4 | 8 | 🟠 **12: `R-06`, `R-07`, `R-09`** | 🔴 **16: `R-04`, `R-05`** | 🔴 **20: `R-01`, `R-03`** |
| **3 — Media** | 3 | 🟡 **6: `R-12`** | 🟡 **9: `R-11`** | 🟠 **12: `R-08`, `R-10`** | 15 |

- **5 Críticos P1 (`41,7 %`)** · **5 Altos P2 (`41,7 %`)** · **2 Medios P3 (`16,6 %`)** · **0 Bajos (`0,0 %`)**.
- El **`83,3 %` (`10 de 12`)** requiere atención inmediata o a corto plazo.

---

## 9. Riesgo Más Crítico (`R-01`) y Hoja de Ruta Priorizada (3.4)

> **Riesgo más crítico — `R-01` (`P=4 × I=5 = 20`, Crítico P1):** Ransomware sobre servidores y respaldos. Sin segmentación `VLAN` ni copias aisladas, puede paralizar simultáneamente todas las dependencias municipales y destruir respaldos en línea.

| Fase / Prioridad | Horizonte | Riesgos Atendidos | Medidas de Tratamiento Clave |
| :--- | :---: | :--- | :--- |
| **P1 — Inmediata** | `0 – 30 días` | `R-01` a `R-05` (`5`) | **Backups `3-2-1` offline/inmutables**, `EDR`, `MFA`, `RBAC`/consultas preparadas, bloqueo `USB` y `VLAN`. |
| **P2 — Corto plazo** | `1 – 3 meses` | `R-06` a `R-10` (`5`) | `WAF` y parches CMS en `huamboya.gob.ec`, Wi-Fi Invitados aislado (`WPA2/WPA3`), bajas formales, sin admin local y `UPS`. |
| **P3 — Mediano plazo** | `3 – 6 meses` | `R-11` y `R-12` (`2`) | Cifrado/`MDM` con borrado remoto en móviles de campo, `rate limiting` y tablero de logs (`Wazuh`). |

---

## 10. Conclusiones y Continuidad Incremental (Entregas 02 – 04)

- **Criticidad demostrada:** el **`66,7 %` (`8 de 12`) de los activos** del GAD Huamboya son críticos y el **`83,3 %` (`10 de 12`) de los riesgos** son Críticos o Altos.
- **Solución priorizada:** implementar **respaldos 3-2-1 offline, MFA, mínimo privilegio y segmentación VLAN** reduce la exposición más severa y alinea el municipio con `ISO 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8.1`, `EGSI v3.0` y `LOPDP`.
- **Hoja de ruta hacia siguientes entregas:**
  - **Entrega 02 (Web):** análisis OWASP en laboratorio controlado y controles de desarrollo seguro (`R-06`, `R-02`).
  - **Entrega 03 (BD):** esquema `RBAC`, prevención `SQLi`, respaldos y hardening (`R-03`, `R-04`, `R-08`).
  - **Entrega 04 (Redes/Final):** simulación LAN/Wi-Fi, tráfico Wireshark, propuesta integral y video final (`R-05`, `R-07`, `R-01`).

> **Referencias APA 7 (`≤ 5 años`):** CIS (2024) · GAD Huamboya (2026) · INEC (2023) · ISO (2022a, 2022b) · MINTEL (2024) · NIST (2024) · Presidencia del Ecuador (2023).
