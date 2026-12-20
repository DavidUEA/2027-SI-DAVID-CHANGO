# UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)
## FACULTAD DE CIENCIAS DE LA TIERRA — INGENIERÍA EN TELECOMUNICACIONES E INFORMÁTICA

---

### INFORME DE PRÁCTICAS — AVANCE INCREMENTAL #01 (FASES 1, 2 Y 3)

| Dato Informativo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Unidad de Organización Curricular** | Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Guía de Prácticas** | Guía de Prácticas #01 — Componente Práctico - Experimental (Entrega 01 de 4) |
| **Título de la Práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de Práctica** | Prácticas Experimentales de Escritorio (Opción C: datos públicos + modelo académico controlado) |
| **Entidad de Referencia** | Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Huamboya (Provincia de Morona Santiago, Ecuador) |
| **Portal Público de Referencia** | `https://www.huamboya.gob.ec/` |
| **Estudiante** | David Chango |
| **Fecha** | 2026 |

---

## 1. Introducción

La digitalización de los gobiernos autónomos descentralizados ha optimizado la prestación de servicios ciudadanos mediante portales web, plataformas de transparencia activa, gestión documental electrónica, recaudación tributaria y administración catastral. Sin embargo, la creciente exposición tecnológica convierte a las entidades municipales en objetivos frecuentes de ransomware, campañas de phishing, robo de credenciales, abuso de privilegios y fallas de configuración en redes e infraestructura (National Institute of Standards and Technology [NIST], 2024; Center for Internet Security [CIS], 2024). En este escenario, proteger los activos de información bajo los principios de **confidencialidad, integridad y disponibilidad (CID)**, junto con la trazabilidad y la continuidad de los servicios, resulta esencial para sostener la operación pública y la confianza ciudadana (International Organization for Standardization [ISO], 2022a).

Para abordar estos desafíos de forma estructurada, los estándares internacionales vigentes ofrecen marcos complementarios. La norma **ISO/IEC 27001:2022** establece los requisitos para implantar, operar y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en el análisis de riesgos, mientras que **ISO/IEC 27002:2022** detalla el catálogo de 93 controles organizacionales, de personas, físicos y tecnológicos (ISO, 2022a, 2022b). Por su parte, el **NIST Cybersecurity Framework (CSF) 2.0** incorpora la función transversal de *Gobernar* junto con *Identificar, Proteger, Detectar, Responder y Recuperar* (NIST, 2024), y los **CIS Critical Security Controls v8 / v8.1** traducen dichas directrices en controles técnicos priorizados altamente aplicables a entidades con presupuestos acotados (CIS, 2024).

En el Ecuador, la seguridad de la información en el sector público cuenta además con respaldo normativo obligatorio. El **Reglamento General de la Ley Orgánica de Protección de Datos Personales (LOPDP)** exige a las entidades estatales implementar medidas técnicas, organizativas y jurídicas proporcionales al volumen de datos ciudadanos tratados (Presidencia de la República del Ecuador, 2023). De manera paralela, el Ministerio de Telecomunicaciones y de la Sociedad de la Información (MINTEL) emitió el **Esquema Gubernamental de Seguridad de la Información (EGSI) versión 3.0** mediante el Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003, armonizando el gobierno de ciberseguridad estatal con los estándares ISO/IEC 27000 (MINTEL, 2024).

El presente **Informe de Avance #01** desarrolla de manera íntegra las **Secciones 1, 2 y 3** de la Guía de Prácticas #01 aplicadas al **GAD Municipal del Cantón Huamboya**, ubicado en la provincia de Morona Santiago, que atiende a **10.830 habitantes** distribuidos entre la cabecera cantonal Huamboya y la parroquia rural Chiguaza (Instituto Nacional de Estadística y Censos [INEC], 2023). Este trabajo establece el inventario clasificado de activos CID, la arquitectura tecnológica modelada, el marco de estándares y controles, y la matriz de riesgos 5×5 priorizada que servirán de base incremental para las Entregas 02 (Seguridad Web), 03 (Bases de Datos) y 04 (Redes LAN/Inalámbricas, Tráfico y Propuesta Integral).

---

## 2. Desarrollo

### 2.1 Escenario de Aprendizaje, Procedencia de Datos y Declaración Ética

Las actividades se ejecutaron en modalidad de **práctica experimental de escritorio** bajo la **Opción C** (organización pública real caracterizada exclusivamente a partir de información pública oficial, complementada con un modelo técnico académico). Todo dato utilizado se identifica mediante la siguiente convención:

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Dato público oficial:** verificado en `huamboya.gob.ec` (`LOTAIP` Art. 19 y Art. 24) o `INEC` (Censo 2022). |
| 🟣 | **Dato modelado académicamente:** supuesto técnico interno de escritorio; **no representa la infraestructura real**. |
| 🟢🟣 | **Dato híbrido:** servicio o activo de existencia pública cuyos parámetros internos y valoración CID son modelados. |
| ⚪ | **Referencia normativa:** estándar, control o metodología (`ISO/IEC 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8`, `EGSI v3.0`, `LOPDP`). |

> **Declaración ética y de seguridad:** En estricto cumplimiento de la Guía de Prácticas #01, **no se realizó ningún escaneo, prueba de vulnerabilidades, enumeración activa ni acceso no autorizado** sobre `huamboya.gob.ec` ni sobre ningún sistema real del municipio. Asimismo, este documento **no contiene contraseñas, direcciones IP reales, nombres reales de funcionarios, datos personales ni diagramas de la red real**. El registro completo consta en [Evidencia 00](../evidencias/00-registro-procedencia-datos.md).

---

### Sección 1. Caracterización del Entorno Organizacional y Activos de Información

#### 1.1 Selección del entorno organizacional
Se seleccionó una **entidad pública local ecuatoriana**: el **Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Huamboya** (🟢), perteneciente a la provincia de **Morona Santiago**, región amazónica del Ecuador. Su sede principal se localiza en la Calle 16 de Octubre, frente al Parque Central de la cabecera cantonal Huamboya, con jurisdicción sobre la parroquia urbana **Huamboya** y la parroquia rural **Chiguaza** (GAD Municipal del Cantón Huamboya, 2026; INEC, 2023).

#### 1.2 Contexto general de la organización

| Atributo | Descripción en el Escenario del GAD Municipal de Huamboya | Origen |
| :--- | :--- | :---: |
| **Nombre de la organización** | Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Huamboya (escenario académico controlado). | 🟢 |
| **Actividad principal** | Planificación del desarrollo cantonal, prestación de servicios públicos municipales (agua potable, alcantarillado, vialidad, ordenamiento territorial, avalúos y catastros, recaudación tributaria, desarrollo productivo y social) y transparencia (`COOTAD` / `LOTAIP`). | 🟢 |
| **Número aproximado de usuarios** | **~95 usuarios internos** modelados (servidores públicos administrativos, técnicos y operativos) y **10.830 habitantes** como usuarios externos potenciales (`1.312` urbana y `9.518` rural según Censo INEC 2022). | 🟢🟣 |
| **Áreas o departamentos** | **Gobernantes:** Concejo Municipal, Alcaldía. **Asesoría/Control:** Procuraduría Síndica (Comisaría), Planificación y Ordenamiento Territorial (Avalúos y Catastros, Gestión de Riesgos). **Valor:** Obras y Servicios Públicos; Desarrollo Productivo, Económico y Social. **Apoyo:** Secretaría General, Dirección Financiera (Presupuesto, Contabilidad, Rentas, Recaudación, Tesorería), Dirección Administrativa (TIC), Talento Humano, Comunicación, Tránsito. **Adscritos:** Registro de la Propiedad y Cuerpo de Bomberos. | 🟢 |
| **Servicios tecnológicos utilizados** | Portal web institucional, correo electrónico institucional (`Webmail`), red LAN cableada en el Palacio Municipal, red inalámbrica Wi-Fi, compartición de archivos, respaldos e interoperabilidad con plataformas del Estado. | 🟢🟣 |
| **Sistemas de información principales** | Portal Web y Módulo `LOTAIP` (`huamboya.gob.ec` y enlace `gob.ec`), **Sistema Quipux** (gestión documental oficial), **Global GAD** (gestión financiera, tributaria y catastral), **SIGAI** (sistema institucional) y **Webmail**. | 🟢 |
| **Conectividad interna y externa** | **Interna:** red LAN Ethernet y Wi-Fi en el Palacio Municipal (modelada). **Externa:** enlace ISP a Internet para servicios públicos, `Quipux`/`gob.ec` y sincronización desde territorio (parroquia Chiguaza), con necesidad de enlace redundante. | 🟣 |
| **Necesidades de protección** | Resguardar datos personales (`LOPDP`), asegurar integridad de catastros y recaudación, mantener disponibilidad de servicios y transparencia `LOTAIP`, y alinear el municipio al `EGSI v3.0`. | 🟢⚪ |

#### 1.3 y 1.4 Inventario y clasificación de activos de información (CID)
Se identificaron **12 activos de información** cubriendo todas las categorías exigidas por la guía, valorados del `1` (Bajo) al `4` (Crítico) en **Confidencialidad (C), Integridad (I) y Disponibilidad (D)**. El detalle y la versión en hoja de cálculo constan en [Evidencia 01](../evidencias/01-inventario-activos-cid.md) y [`01-inventario-activos-cid.csv`](../evidencias/01-inventario-activos-cid.csv):

| ID | Categoría | Activo de Información | C | I | D | Prom. | Criticidad | Origen |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT-01** | Bases de datos | Base de Datos Municipal Central (`Global GAD` / Financiero y Catastros) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-02** | Información sensible | Datos personales, nómina y expedientes ciudadanos (`LOPDP`) | 4 | 4 | 3 | **3,67** | **Crítico** | 🟢🟣 |
| **ACT-03** | Autenticación | Servidor de Identidad, Directorio y Credenciales (~95 usuarios) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟣 |
| **ACT-04** | Aplicación web | Portal Web Institucional (`huamboya.gob.ec`) y Módulo `LOTAIP` | 1 | 4 | 4 | **3,00** | **Alto** | 🟢 |
| **ACT-05** | Aplicación web | Aplicativos de Gestión Municipal (`Global GAD` y `SIGAI`) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-06** | Servicios en la nube | Sistema Documental `Quipux` y Correo Institucional (`Webmail`) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-07** | Servidores | Servidores Institucionales (Aplicaciones, Archivos y Respaldos) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟣 |
| **ACT-08** | Redes LAN/Wi-Fi | Red LAN Institucional (Router, Switches y Cableado) | 3 | 4 | 4 | **3,67** | **Crítico** | 🟣 |
| **ACT-09** | Redes LAN/Wi-Fi | Red Inalámbrica Wi-Fi Municipal (Corporativa e Invitados) | 3 | 3 | 3 | **3,00** | **Alto** | 🟣 |
| **ACT-10** | Equipos informáticos | Estaciones de Trabajo (~85 PCs y ~10 portátiles) | 3 | 3 | 3 | **3,00** | **Alto** | 🟣 |
| **ACT-11** | Dispositivos móviles | Tablets, smartphones institucionales y equipos GPS de campo | 3 | 3 | 2 | **2,67** | **Medio** | 🟣 |
| **ACT-12** | Información sensible | Archivo de Respaldos (`Backups`) y Actas del Concejo | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |

De los **12 activos**, **8 son Críticos (`66,7 %`)**, **3 son Altos (`25,0 %`)**, **1 es Medio (`8,3 %`)** y **0 son Bajos (`0,0 %`)**.

#### 1.5 Diagrama general del entorno tecnológico (Modelo académico)
El diagrama conceptual incluye usuarios externos e internos, áreas del GAD segmentadas en VLANs, red inalámbrica separada, zona DMZ para `huamboya.gob.ec`, servicios estatales (`Quipux`, `Gob.ec`, `Webmail`), servidores, base de datos central y controles propuestos (**sin direcciones IP reales**). Está disponible en [Evidencia 02 (Mermaid)](../evidencias/02-diagrama-entorno-tecnologico.md) y en formato editable Draw.io [`02-diagrama-entorno-tecnologico.drawio`](../evidencias/02-diagrama-entorno-tecnologico.drawio).

> **AVISO:** **Modelo académico, no representa la red real** del GAD Municipal del Cantón Huamboya.

```mermaid
flowchart TB
    AVISO["MODELO ACADÉMICO — NO REPRESENTA LA RED REAL<br/>Entorno Tecnológico Modelado: GAD Municipal del Cantón Huamboya"]
    CIU["Ciudadanía (10.830 hab.)"] <--> INET(("INTERNET"))
    INET <--> NUBE["Servicios Estatales / Nube<br/>Quipux · Gob.ec · Webmail"]
    INET <--> FW["Firewall Perimetral + WAF + VPN<br/>(Propuesto)"]
    CAMPO["Equipos de Campo (MDM)"] <-. VPN .-> FW
    FW <--> DMZ["DMZ: Portal huamboya.gob.ec + LOTAIP"]
    FW -. Logs .-> SIEM["Monitoreo SIEM / Wazuh (Propuesto)"]
    FW <--> CORE["Switch Core Administrable<br/>(VLAN + ACL + Port Security)"]
    CORE <--> V10["VLAN 10: Gobernantes y Asesoría (~18)"]
    CORE <--> V20["VLAN 20: Financiero y Catastros (~28)"]
    CORE <--> V30["VLAN 30: Operativo y Apoyo (~49)"]
    CORE <-.-> V50["VLAN 50: Wi-Fi Corp WPA2/WPA3 + Invitados Aislado"]
    CORE <--> V40["VLAN 40: Servidores Global GAD/SIGAI, Identidad MFA, BD Central y Backups 3-2-1"]
    AVISO ~~~ CIU
```

---

### Sección 2. Análisis de Fundamentos, Modelos y Estándares de Seguridad Informática

#### 2.1 Conceptos básicos aplicados al escenario

| Concepto | Aplicación en el Escenario del GAD Municipal de Huamboya |
| :--- | :--- |
| **Confidencialidad** | Restringir el acceso a datos personales, nómina, expedientes jurídicos y catastros reservados exclusivamente a roles autorizados (`LOPDP`). |
| **Integridad** | Garantizar que catastros, títulos de crédito, recaudación en `Global GAD`, actas del Concejo (`LOTAIP` Art. 24) y publicaciones web no sufran alteraciones indebidas. |
| **Disponibilidad** | Sostener los servicios municipales y el portal `huamboya.gob.ec` frente a cortes eléctricos amazónicos, fallas de hardware o incidentes de ransomware. |
| **Autenticación** | Verificar individualmente la identidad de los ~95 funcionarios mediante credenciales robustas y **autenticación multifactor (`MFA`)** en servicios críticos. |
| **Autorización** | Aplicar **mínimo privilegio** y segregación de funciones (ventanilla de recaudación separada de edición catastral y administración TIC). |
| **Trazabilidad** | Centralizar registros (`logs`) de inicios de sesión, consultas a BD, firewall y servidores para auditoría interna y Contraloría. |
| **No repudio** | Garantizar mediante firma electrónica institucional (como en `Quipux`) y bitácoras inmutables la atribución de oficios, contratos y registros financieros. |
| **Continuidad de servicios** | Respaldar la operación mediante copias **3-2-1** offline/inmutables, `UPS` y pruebas trimestrales de restauración. |

#### 2.2 Estándares internacionales y marco normativo nacional

| Estándar / Normativa | Versión | Códigos / Componentes Reales Aplicados | Rol en el Esquema del GAD |
| :--- | :---: | :--- | :--- |
| **ISO/IEC 27001** | `2022` | Cláusulas `4–10` y `Anexo A` | Marco del SGSI basado en riesgos y mejora continua (ISO, 2022a). |
| **ISO/IEC 27002** | `2022` | `5.1`, `5.15`, `5.17`, `5.30`, `5.34`, `6.3`, `7.1`, `7.11`, `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.28` | Selección e implementación de controles físicos, organizacionales y tecnológicos (ISO, 2022b). |
| **NIST CSF 2.0** | `2024` | `GV.OC`, `ID.AM`, `ID.RA`, `PR.AA`, `PR.AT`, `PR.DS`, `PR.PS`, `PR.IR`, `DE.CM`, `RS.MA`, `RC.RP` | Organización en 6 funciones y priorización basada en perfil de riesgo (NIST, 2024). |
| **CIS Controls v8** | `v8.1 (2024)` | `CIS 1`, `CIS 2`, `CIS 3`, `CIS 4`, `CIS 5`, `CIS 6`, `CIS 7`, `CIS 8`, `CIS 9`, `CIS 10`, `CIS 11`, `CIS 12`, `CIS 13`, `CIS 14` | Controles técnicos concretos y verificables para gobiernos locales (CIS, 2024). |
| **EGSI v3.0 (MINTEL)** | `2024` | Acuerdo Ministerial `MINTEL-MINTEL-2024-0003` | Cumplimiento obligatorio en ciberseguridad para el sector público ecuatoriano (MINTEL, 2024). |
| **Reglamento LOPDP** | `2023` | Decreto Ejecutivo N.° `904` y `LOPDP Art. 38` | Protección técnica y jurídica de datos personales supervisada por la `SPDP` (Presidencia de la República del Ecuador, 2023). |

#### 2.3 y 2.4 Diez controles físicos y lógicos justificados y tabla relacional
Se definieron **10 controles justificados (`CTRL-01` a `CTRL-10`)** que cubren las medidas exigidas por la guía: (1) control de acceso físico biométrico/bitácora al cuarto técnico, (2) protección eléctrica `UPS` y ambiental, (3) respaldos **3-2-1** offline e inmutables, (4) antivirus/`EDR` centralizado, (5) gestión mensual de parches, (6) política de contraseñas ≥ 12 caracteres y `MFA` obligatorio, (7) políticas de usuarios, `RBAC`, bajas formales con Talento Humano, retiro de admin local y control `USB`, (8) registro centralizado de eventos (`Wazuh`/`Syslog`), (9) segmentación `VLAN`/`ACL`/`DMZ`/Wi-Fi aislado (`WPA2/WPA3`, sin `WPS`), y (10) cifrado en tránsito (`HTTPS/HSTS`, `SPF/DKIM/DMARC`) y en reposo (`BD`, backups y `MDM`).

Tanto el detalle de los **10 controles** (mapeados a `ISO/IEC 27002:2022`, `NIST CSF 2.0` y `CIS v8`) como la **Tabla Relacional completa (`REL-01` a `REL-12`)** se encuentran en [Evidencia 03](../evidencias/03-estandares-y-controles.md).

---

### Sección 3. Gestión del Riesgo, Amenazas y Vulnerabilidades

#### 3.1 y 3.2 Amenazas identificadas y perfiles de atacantes
Se analizaron las **11 amenazas** previstas en la guía contextualizadas al GAD Huamboya (*malware/ransomware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas*) y los **7 perfiles de atacantes**:

| Perfil de Atacante | Motivación / Capacidad | Escenario Probable en el GAD Huamboya |
| :--- | :--- | :--- |
| **Usuario interno negligente** | Sin mala intención; descuido o falta de formación. | Abre adjuntos de phishing, conecta `USB` personales o guarda archivos con datos `LOPDP` sin cifrar. |
| **Usuario interno malintencionado** | Lucro, represalia o filtración deliberada con acceso legítimo. | Modifica avalúos/recaudaciones o extrae información aprovechando privilegios excesivos o bajas tardías. |
| **Ciberdelincuente** | Lucro económico organizado (extorsión/venta de datos). | Lanza campañas de phishing y ransomware esperando ausencia de `MFA` y backups aislados. |
| **Atacante externo** | Capacidad técnica media-alta sobre servicios expuestos. | Explota vulnerabilidades del portal `huamboya.gob.ec` o intenta intrusión por credenciales filtradas. |
| **Bot automatizado** | Escaneo continuo masivo sin objetivo específico. | Busca plugins desactualizados, fuerza bruta en formularios y sondeos automatizados. |
| **Competidor desleal / Interés político** | Desprestigio institucional o ventaja indebida. | Defacement del portal o filtración de procesos de contratación pública. |
| **Actor oportunista** | Aprovecha descuidos físicos o inalámbricos locales. | Se conecta a puertos libres en atención ciudadana, Wi-Fi mal aislada o sustrae equipos de campo. |

#### 3.3 y 3.4 Matriz de riesgos 5×5, mapa de calor y hoja de ruta priorizada
Se evaluaron **12 riesgos** (`R-01` a `R-12`) mediante la matriz **5×5** ($\text{NR} = \text{Probabilidad} \times \text{Impacto}$). La matriz íntegra, el **mapa de calor 5×5** y la hoja de ruta detallada constan en [Evidencia 04](../evidencias/04-matriz-riesgos-5x5.md) y [`04-matriz-riesgos-5x5.csv`](../evidencias/04-matriz-riesgos-5x5.csv).

| Prioridad | Nivel (`P × I`) | Cantidad | Porcentaje | Escenarios de Riesgo | Horizonte y Controles Prioritarios |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **P1 — Inmediata** | 🔴 Crítico (`15–25`) | **5** | **41,7 %** | `R-01` Ransomware/Backups (`20`), `R-02` Phishing/MFA (`20`), `R-03` Ataque BD/Global GAD (`20`), `R-04` Fuga `LOPDP` (`16`), `R-05` LAN plana (`16`) | `0–30 días`: backups `3-2-1` offline, `MFA`, `RBAC`/consultas preparadas, bloqueo `USB` y `VLAN`. |
| **P2 — Corto plazo** | 🟠 Alto (`10–14`) | **5** | **41,7 %** | `R-06` Portal Web (`12`), `R-07` Wi-Fi (`12`), `R-08` Bajas/cuentas (`12`), `R-09` PCs/admin local (`12`), `R-10` Físico/UPS (`12`) | `1–3 meses`: `WAF` y parches CMS, Wi-Fi Invitados aislado (`WPA2/WPA3`), bajas formales, sin admin local y `UPS`. |
| **P3 — Mediano plazo** | 🟡 Medio (`5–9`) | **2** | **16,6 %** | `R-11` Móviles de campo (`9`), `R-12` Escaneo/DoS menor (`6`) | `3–6 meses`: cifrado/`MDM` con borrado remoto, `rate limiting` y monitoreo centralizado (`Wazuh`). |
| **Total** | — | **12** | **100,0 %** | **`10 de 12 riesgos (83,3 %)` en P1 y P2** | Base directa para las Entregas 02, 03 y 04. |

El riesgo más crítico priorizado es **`R-01` (NR = 20: Ransomware sobre servidores y respaldos)** debido a su capacidad de detener simultáneamente todas las dependencias municipales y destruir copias de seguridad conectadas a una red plana; su tratamiento combina **respaldos 3-2-1 offline/inmutables (`CTRL-03`)**, **EDR (`CTRL-04`)**, **parcheo crítico (`CTRL-05`)** y **segmentación VLAN (`CTRL-09`)**.

---

## 3. Resultados (Parciales — Entrega 01)

1. **Trazabilidad documental y ética (Opción C):** Se consolidó un registro verificable de procedencia de datos (`🟢/🟣/🟢🟣/⚪`) apoyado en `huamboya.gob.ec` (`LOTAIP` Art. 19 y Art. 24) y el Censo INEC 2022, sin realizar pruebas sobre infraestructura real.
2. **Inventario CID y modelo arquitectónico:** Se inventariaron **12 activos**, confirmando que el **66,7 % (`8` activos)** posee criticidad máxima, y se construyó el diagrama general en Mermaid y Draw.io debidamente rotulado como *"Modelo académico, no representa la red real"*.
3. **Alineación multi-estándar:** Se estructuraron **10 controles físicos y lógicos justificados** y **12 relaciones activo–control** mapeados a códigos reales de `ISO/IEC 27001/27002:2022`, `NIST CSF 2.0`, `CIS Controls v8/v8.1`, `EGSI v3.0` y `Reglamento LOPDP`.
4. **Matriz de riesgos 5×5 y hoja de ruta:** Se evaluaron **12 escenarios de riesgo** (`5` Críticos `41,7 %`, `5` Altos `41,7 %`, `2` Medios `16,6 %`), estableciendo una hoja de ruta priorizada (`0–30 días`, `1–3 meses` y `3–6 meses`) que encadena directamente las entregas técnicas posteriores.

---

## 4. Conclusiones (Parciales — Entrega 01)

- El análisis de la primera entrega demuestra que un gobierno cantonal amazónico como el **GAD Municipal del Cantón Huamboya** custodia activos de alta sensibilidad jurídica y financiera (**66,7 % de los activos en nivel Crítico**), por lo que requiere controles proporcionales alineados con `ISO/IEC 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8`, `EGSI v3.0` y la `LOPDP`.
- El **83,3 % de los riesgos evaluados (`10 de 12`)** se concentra en los niveles **Crítico (P1)** y **Alto (P2)**, destacándose el ransomware sobre servidores y respaldos (`R-01`, NR = 20), el phishing sin `MFA` (`R-02`, NR = 20) y los ataques a la base de datos central (`R-03`, NR = 20).
- Atender prioritariamente los controles de mayor impacto reductor de riesgo —respaldos **3-2-1** inmutables/offline, `MFA`, mínimo privilegio `RBAC` y segmentación `VLAN`— proporciona la línea base coherente para profundizar en **Seguridad Web (Entrega 02)**, **Bases de Datos (Entrega 03)** y **Redes LAN/Inalámbricas y Tráfico (Entrega 04)**.

---

## 5. Bibliografía (Norma APA 7ma. Edición)

Center for Internet Security [CIS]. (2024). *CIS critical security controls* (Version 8.1). https://www.cisecurity.org/controls/cis-controls

Gobierno Autónomo Descentralizado Municipal del Cantón Huamboya. (2026). *Portal institucional, estructura orgánica por procesos, servicios en línea y transparencia (LOTAIP)*. https://www.huamboya.gob.ec/

Instituto Nacional de Estadística y Censos [INEC]. (2023). *Resultados del Censo Ecuador 2022: Población y vivienda — Cantón Huamboya, provincia de Morona Santiago*. https://www.censoecuador.gob.ec/

International Organization for Standardization [ISO]. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC Standard No. 27001:2022). ISO. https://www.iso.org/standard/27001

International Organization for Standardization [ISO]. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC Standard No. 27002:2022). ISO. https://www.iso.org/standard/75652.html

Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL]. (2024). *Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003: Esquema Gubernamental de Seguridad de la Información (EGSI) versión 3.0*. Registro Oficial del Ecuador. https://www.telecomunicaciones.gob.ec/

National Institute of Standards and Technology [NIST]. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29

Presidencia de la República del Ecuador. (2023). *Decreto Ejecutivo N.° 904: Reglamento General de la Ley Orgánica de Protección de Datos Personales*. Registro Oficial Suplemento N.° 435. https://www.spdp.gob.ec/

---

## 6. Anexos Enlazados

| Anexo | Archivo | Descripción |
| :---: | :--- | :--- |
| **A** | [`../evidencias/00-registro-procedencia-datos.md`](../evidencias/00-registro-procedencia-datos.md) | Registro de procedencia de datos (LOTAIP Art. 19 y 24, INEC 2022 y supuestos académicos). |
| **B** | [`../evidencias/01-inventario-activos-cid.md`](../evidencias/01-inventario-activos-cid.md) · [`.csv`](../evidencias/01-inventario-activos-cid.csv) | Inventario de 12 activos con clasificación CID y columna de origen (`🟢/🟣/🟢🟣/⚪`). |
| **C** | [`../evidencias/02-diagrama-entorno-tecnologico.md`](../evidencias/02-diagrama-entorno-tecnologico.md) · [`.drawio`](../evidencias/02-diagrama-entorno-tecnologico.drawio) | Diagrama general en Mermaid y archivo editable Draw.io (*"Modelo académico, no representa la red real"*). |
| **D** | [`../evidencias/03-estandares-y-controles.md`](../evidencias/03-estandares-y-controles.md) | Tabla de estándares (`ISO 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8`, `EGSI v3.0`, `LOPDP`), 10 controles justificados y tabla relacional. |
| **E** | [`../evidencias/04-matriz-riesgos-5x5.md`](../evidencias/04-matriz-riesgos-5x5.md) · [`.csv`](../evidencias/04-matriz-riesgos-5x5.csv) | Matriz de riesgos 5×5 (12 riesgos), mapa de calor 5×5 y hoja de ruta priorizada. |
| **F** | [`../presentacion/presentacion-entrega-01-marp.md`](../presentacion/presentacion-entrega-01-marp.md) | Presentación de 10 diapositivas en formato Marp (`16:9`). |
| **G** | [`../guion-video/guion-video-entrega-01.md`](../guion-video/guion-video-entrega-01.md) | Guion de video cronometrado (5–7 min, lámina por lámina). |
