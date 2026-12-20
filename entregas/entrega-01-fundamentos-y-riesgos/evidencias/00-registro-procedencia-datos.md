# Evidencia 00 — Registro de Procedencia de Datos (Opción C)

**Organización de referencia:** Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Huamboya (Provincia de Morona Santiago, Ecuador)  
**Portal público oficial:** `https://www.huamboya.gob.ec/`  
**Modalidad:** Opción C — Entidad pública real caracterizada a partir de fuentes abiertas oficiales, complementada con un entorno técnico **modelado académicamente** en escritorio.

---

## 1. Convención de Etiquetas de Procedencia

| Etiqueta | Categoría | Significado |
| :---: | :--- | :--- |
| 🟢 | **Dato público oficial** | Verificado exclusivamente en fuentes públicas oficiales (`huamboya.gob.ec`, LOTAIP Art. 19 y Art. 24, INEC Censo 2022). |
| 🟣 | **Dato modelado académicamente** | Parámetro técnico simulado con fines educativos (topología lógica, VLANs, servidores internos, conteo estimado de PCs). **No representa la red ni infraestructura real.** |
| 🟢🟣 | **Dato híbrido (público + modelado)** | Elemento de existencia pública (portal web, direcciones municipales, `Global GAD`, `SIGAI`, `Quipux`, `Webmail`) cuyos detalles técnicos internos o valoración CID se modelan académicamente. |
| ⚪ | **Referencia normativa / estándar** | Criterio técnico, control, código o umbral extraído de estándares vigentes (`ISO/IEC 27001:2022`, `ISO/IEC 27002:2022`, `NIST CSF 2.0`, `CIS v8/v8.1`, `EGSI v3.0`, `LOPDP`). |

---

## 2. Mapeo de Fuentes Públicas Oficiales (LOTAIP Art. 19 y Art. 24 + INEC)

| Origen | Fuente Pública Oficial (2022–2026) | Información Pública Extraída | Apartados de la Entrega 01 que Alimenta |
| :---: | :--- | :--- | :--- |
| 🟢 | **Portal Web** (`huamboya.gob.ec`) | Misión institucional, ubicación física (Calle 16 de Octubre, frente al Parque Central, Huamboya, Morona Santiago), servicios en línea publicados (`Webmail`, `Quipux`, `Global GAD`, `SIGAI`, `LOTAIP`, enlaces `gob.ec`). | **1.1, 1.2 y 1.3** (Contexto general, servicios y sistemas principales). |
| 🟢 | **LOTAIP Art. 19 — Estructura orgánica funcional** | Estatuto Orgánico por Procesos: Concejo Municipal, Alcaldía, Direcciones (Administrativa, Financiera, Planificación/Avalúos y Catastros, Obras y Servicios Públicos, Desarrollo Productivo y Social, Procuraduría Síndica, Secretaría General, Talento Humano, Comunicación, Tránsito) y entidades adscritas (Registro de la Propiedad, Cuerpo de Bomberos). | **1.2 y 1.5** (Áreas/departamentos y segmentación lógica propuesta). |
| 🟢 | **LOTAIP Art. 19 — Base legal y regulaciones** | Ordenanzas municipales, Estatuto Orgánico y marco jurídico aplicable (`COOTAD`, `LOTAIP`). | **2.2** (Políticas internas y marco regulatorio). |
| 🟢 | **LOTAIP Art. 19 — Directorio, distributivo y servicios** | Existencia de puestos por dirección, catálogo de trámites ciudadanos, recaudación, presupuesto y auditorías. *(No se extraen ni almacenan nombres propios, cédulas ni datos personales de funcionarios).* | **1.2, 1.3, 1.4 y 3.2** (Escala organizacional, activos sensibles y perfiles internos). |
| 🟢 | **LOTAIP Art. 24 — Obligaciones específicas GAD** | Resoluciones del Concejo Cantonal, actas de sesiones, ordenanzas vigentes y planificación territorial (`PDOT` / `PUGS`). | **1.3, 1.4 y 2.1** (Integridad, no repudio y preservación histórica). |
| 🟢 | **INEC — Censo de Población y Vivienda 2022** | Población cantonal oficial de **10.830 habitantes** (1.312 urbana y 9.518 rural), distribuidos en la parroquia urbana **Huamboya** y la parroquia rural **Chiguaza**. | **1.1 y 1.2** (Alcance territorial y volumen de usuarios externos potenciales). |

---

## 3. Delimitación de Supuestos Académicos Modelados

| Origen | Componente Modelado | Supuesto Académico Utilizado | Aclaración de Seguridad |
| :---: | :--- | :--- | :--- |
| 🟣 | **Usuarios internos y endpoints** | Base estimada de `~95` servidores públicos internos, `~85` PCs de escritorio, `~10` portátiles y dispositivos móviles de campo. | Estimación docente para dimensionamiento; no corresponde a un inventario real del GAD. |
| 🟣 | **Topología LAN / Wi-Fi / DMZ** | Segmentación conceptual en 5 VLANs lógicas (`VLAN 10` a `VLAN 50`), zona DMZ y Firewall/WAF/VPN perimetral. | **Modelo académico, no representa la red real** ni contiene direcciones IP reales. |
| 🟣 | **Servidores y cuarto técnico** | Cuarto técnico en Palacio Municipal con servidores de aplicaciones, identidad, base de datos central y respaldos `3-2-1`. | Modelo de referencia para evaluar controles físicos y lógicos. |
| ⚪ | **Escalas CID y Matriz 5×5** | Valoración CID (`1–4`) y matriz de riesgos (`Probabilidad 1–5 × Impacto 1–5`) alineadas con `ISO/IEC 27001/27002:2022`, `NIST CSF 2.0` y `CIS v8`. | Parámetros metodológicos propios de la práctica de escritorio. |

---

## 4. Declaración Ética y de Confidencialidad

1. **Cero pruebas sobre sistemas reales:** No se ejecutaron escaneos de puertos, consultas DNS invasivas, enumeración de subdominios, análisis de vulnerabilidades ni accesos no autorizados sobre `huamboya.gob.ec` ni sobre ningún equipo real del GAD Municipal de Huamboya.
2. **Privacidad garantizada:** Este repositorio **no contiene** nombres reales de funcionarios, contraseñas, tokens, direcciones IP reales, correos personales ni datos personales de ciudadanos.
