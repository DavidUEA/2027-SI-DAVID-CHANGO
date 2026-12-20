# Guion de Video — Entrega 01 (Lámina por Lámina)

**Proyecto:** Esquema Integral de Seguridad Informática — GAD Municipal del Cantón Huamboya  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica  
**Duración objetivo:** **6 minutos** (rango exigido: `5 a 7 minutos` · extensión verificada: `765 palabras`, dentro del rango `650 a 900 palabras`)  
**Presentación vinculada:** [`../presentacion/presentacion-entrega-01-marp.md`](../presentacion/presentacion-entrega-01-marp.md) (`10` diapositivas Marp 16:9)

---

## Tabla de Cronometraje

| Lámina | Tiempo | Duración | Foco Temático |
| :---: | :---: | :---: | :--- |
| **01** | `0:00 – 0:25` | `25 s` | Portada, estudiante y alcance de la Entrega 01 |
| **02** | `0:25 – 1:00` | `35 s` | Procedencia de datos (`🟢/🟣/🟢🟣/⚪`) y aviso ético Opción C |
| **03** | `1:00 – 1:35` | `35 s` | Contexto del GAD Municipal de Huamboya, población y plataformas |
| **04** | `1:35 – 2:15` | `40 s` | Inventario de 12 activos y clasificación CID (`66,7 %` críticos) |
| **05** | `2:15 – 2:55` | `40 s` | Recorrido por el entorno tecnológico (modelo académico) |
| **06** | `2:55 – 3:35` | `40 s` | Fundamentos y alineación multi-estándar (`ISO`, `NIST`, `CIS v8`, `EGSI`, `LOPDP`) |
| **07** | `3:35 – 4:10` | `35 s` | Los 10 controles físicos y lógicos justificados |
| **08** | `4:10 – 4:45` | `35 s` | Matriz de riesgos 5×5, mapa de calor y distribución (`83,3 %` P1–P2) |
| **09** | `4:45 – 5:30` | `45 s` | Riesgo más crítico (`R-01`, NR=20: Ransomware) y tratamiento prioritario |
| **10** | `5:30 – 6:00` | `30 s` | Conclusiones parciales y puente hacia Entregas 02, 03 y 04 |

---

## Texto Narrado (Lámina por Lámina)

### Lámina 1 — Portada (`0:00 – 0:25`)
Buenos días estimado docente y compañeros. Soy David Chango, estudiante de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. Presento el Avance número uno de la Guía de Prácticas uno de Seguridad Informática, que cubre las secciones uno, dos y tres aplicadas al Gobierno Autónomo Descentralizado Municipal del Cantón Huamboya, en Morona Santiago.

### Lámina 2 — Procedencia de datos y aviso ético (`0:25 – 1:00`)
Trabajamos bajo la Opción C, diferenciando estrictamente los datos públicos de los modelados. Todo lo etiquetado en verde proviene de fuentes abiertas oficiales: el portal huamboya punto gob punto ec, sus reportes LOTAIP artículos diecinueve y veinticuatro, y el Censo INEC dos mil veintidós. En cambio, lo marcado en morado —como las VLANs, servidores y noventa y cinco usuarios estimados— es un modelo académico que no representa la red real. No se ejecutó ningún escaneo ni se incluyeron contraseñas, IPs reales ni datos personales.

### Lámina 3 — Caracterización del GAD de Huamboya (`1:00 – 1:35`)
El GAD Municipal de Huamboya, ubicado frente al Parque Central de la cabecera cantonal, atiende a diez mil ochocientos treinta habitantes en las parroquias Huamboya y Chiguaza. Su estructura orgánica agrupa Alcaldía, Concejo Municipal, Dirección Financiera, Planificación y Catastros, Obras Públicas, Talento Humano, Secretaría General y Registro de la Propiedad. Su operación diaria depende de plataformas publicadas en su portal: el sitio web con transparencia LOTAIP, Global GAD, SIGAI, el sistema documental Quipux y Webmail institucional.

### Lámina 4 — Inventario y clasificación CID (`1:35 – 2:15`)
Inventariamos doce activos de información cubriendo todas las categorías de la guía y los valoramos por Confidencialidad, Integridad y Disponibilidad de uno a cuatro. Ocho activos, equivalentes al sesenta y seis punto siete por ciento, son críticos; tres son altos, con veinticinco por ciento; y uno es medio, con ocho punto tres por ciento. Sobresalen por su criticidad la base de datos municipal central, los datos personales LOPDP, el servidor de identidad, Global GAD, Quipux y el archivo de respaldos.

### Lámina 5 — Entorno tecnológico modelado (`2:15 – 2:55`)
El diagrama general, disponible en Mermaid y Draw punto io bajo el aviso explícito de modelo académico, organiza la arquitectura por zonas. En el exterior interactúan la ciudadanía, Quipux, Gob punto ec y equipos de campo por VPN. En el perímetro proponemos un firewall con WAF y una zona DMZ para el portal huamboya punto gob punto ec. Hacia el interior, segmentamos la LAN en cinco VLANs: Gobernantes, Financiero y Catastros, Operativo, Cuarto Técnico con servidores y base de datos, y Wi-Fi separando red corporativa WPA2 o WPA3 de invitados.

### Lámina 6 — Fundamentos y estándares (`2:55 – 3:35`)
En la sección dos aplicamos los ocho pilares de seguridad —confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad— alineándolos con referentes vigentes. Integramos ISO/IEC 27001 y 27002 versión dos mil veintidós con códigos reales de control, NIST Cybersecurity Framework dos punto cero del dos mil veinticuatro, los controles técnicos CIS versión ocho punto uno, el EGSI versión tres punto cero del MINTEL y el Reglamento de la LOPDP.

### Lámina 7 — Diez controles justificados (`3:35 – 4:10`)
A partir de estos marcos justificamos diez controles físicos y lógicos. En seguridad física definimos acceso biométrico con bitácora al cuarto técnico y respaldo eléctrico UPS con control ambiental frente a cortes amazónicos. En seguridad lógica priorizamos respaldos tres-dos-uno inmutables, antivirus EDR centralizado, parcheo mensual, autenticación multifactor obligatoria, mínimo privilegio sin administrador local, bloqueo de puertos USB, logs centralizados, segmentación VLAN y cifrado en tránsito y en reposo.

### Lámina 8 — Matriz de riesgos cinco por cinco (`4:10 – 4:45`)
En la sección tres evaluamos once amenazas, siete perfiles de atacantes y doce riesgos en una matriz cinco por cinco de probabilidad por impacto. Cinco riesgos resultaron críticos en prioridad uno, equivalentes al cuarenta y uno punto siete por ciento; cinco resultaron altos en prioridad dos, con cuarenta y uno punto siete por ciento; y dos resultaron medios en prioridad tres, con dieciséis punto seis por ciento. En total, diez de los doce riesgos, es decir el ochenta y tres punto tres por ciento, requieren acción inmediata o a corto plazo.

### Lámina 9 — Riesgo más crítico y tratamiento (`4:45 – 5:30`)
El riesgo más crítico priorizado es R-01, con puntuación veinte sobre veinticinco: ransomware sobre servidores y respaldos institucionales. Aunque empata con el phishing sin MFA y los ataques a la base de datos, R-01 es el escenario más grave porque en una red plana paralizaría todas las direcciones municipales y destruiría respaldos conectados en línea. Su tratamiento inmediato en los primeros treinta días integra copias tres-dos-uno con respaldo offline inmutable y pruebas trimestrales, EDR, parcheo crítico y segmentación VLAN para frenar la propagación lateral.

### Lámina 10 — Conclusiones y continuidad (`5:30 – 6:00`)
En conclusión, el GAD Municipal de Huamboya custodia activos de altísima criticidad legal y financiera, y cuatro controles inmediatos —backups tres-dos-uno offline, MFA, mínimo privilegio y VLANs— mitigan la exposición más severa. Sobre esta base continuaremos con la Entrega dos en seguridad web controlada, la Entrega tres en bases de datos y la Entrega cuatro en simulación de redes, tráfico y propuesta integral final. Muchas gracias.
