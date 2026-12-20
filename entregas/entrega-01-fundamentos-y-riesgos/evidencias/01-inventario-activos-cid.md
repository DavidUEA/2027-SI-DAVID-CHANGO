# Evidencia 01 — Inventario y Clasificación de Activos de Información (CID)

**Entidad de referencia:** GAD Municipal del Cantón Huamboya (Morona Santiago, Ecuador)  
**Alcance:** Actividades **1.3** y **1.4** de la Guía de Prácticas #01  
**Leyenda de Origen:** 🟢 Dato público oficial · 🟣 Modelado académicamente · 🟢🟣 Híbrido (público + modelado) · ⚪ Referencia normativa

---

## 1. Escala de Valoración CID (Confidencialidad, Integridad y Disponibilidad)

| Nivel | Valor | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) | Origen |
| :--- | :---: | :--- | :--- | :--- | :---: |
| **Crítico** | 4 | Divulgación genera sanción legal (`LOPDP`/`EGSI`), fraude financiero o daño grave a la ciudadanía. | Alteración no autorizada invalida registros legales, recaudación tributaria o fe pública. | Interrupción `> 4 horas` paraliza servicios municipales esenciales o atención ciudadana. | ⚪ |
| **Alto** | 3 | Divulgación expone datos internos sensibles, expedientes administrativos o gestión clave. | Alteración produce errores operativos graves o retrabajo departamental. | Interrupción `> 24 horas` provoca atrasos significativos en trámites y gestión. | ⚪ |
| **Medio** | 2 | Información interna restringida con impacto moderado ante exposición. | Alteración detectable y corregible sin pérdida legal ni financiera crítica. | Interrupción entre `24 y 72 horas` tolerable con procesos alternos. | ⚪ |
| **Bajo** | 1 | Información de acceso público (`LOTAIP` / difusión cantonal) sin restricción. | Cambios menores reversibles sin impacto operativo relevante. | Interrupción `> 72 horas` con afectación mínima. | ⚪ |

**Umbrales de criticidad global (promedio CID):** `3,50 – 4,00` **Crítico** · `2,75 – 3,49` **Alto** · `2,00 – 2,74` **Medio** · `1,00 – 1,99` **Bajo**.

---

## 2. Inventario de Activos de Información (12 Activos)

| ID | Categoría (Guía 1.3) | Activo de Información | Descripción en el Escenario del GAD Huamboya | Área Responsable | C | I | D | Prom. | Criticidad | Origen |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT-01** | Bases de datos | Base de Datos Municipal Central (`Global GAD` / Financiero y Catastros) | Almacena catastros urbanos/rurales (Huamboya y Chiguaza), títulos de crédito, recaudación tributaria, contabilidad y presupuesto. | Dirección Financiera / Planificación / TIC | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-02** | Información sensible | Datos personales, nómina y expedientes ciudadanos (`LOPDP`) | Registros de contribuyentes, roles de pago, expedientes jurídicos, predios y beneficiarios de programas sociales (sin datos reales en el proyecto). | Talento Humano / Procuraduría / Registro Propiedad | 4 | 4 | 3 | **3,67** | **Crítico** | 🟢🟣 |
| **ACT-03** | Sistemas de autenticación | Servidor de Identidad, Directorio y Credenciales | Controla el inicio de sesión de ~95 usuarios internos en estaciones de trabajo, sistemas municipales (`Global GAD`/`SIGAI`) y acceso remoto. | Dirección Administrativa (TIC) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟣 |
| **ACT-04** | Aplicaciones web | Portal Web Institucional (`huamboya.gob.ec`) y Módulo `LOTAIP` | Sitio público oficial de difusión cantonal, transparencia activa (`LOTAIP` Art. 19 y 24) y enlaces a trámites ciudadanos (`gob.ec`). | Comunicación Social / TIC | 1 | 4 | 4 | **3,00** | **Alto** | 🟢 |
| **ACT-05** | Aplicaciones web | Aplicativos de Gestión Municipal (`Global GAD` y `SIGAI`) | Plataformas web internas de recaudación, emisión de certificados, catastro, gestión administrativa y control. | Dirección Financiera / Administrativa / TIC | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-06** | Servicios en la nube | Sistema Documental `Quipux` y Correo Institucional (`Webmail`) | Gestión oficial de memorandos y oficios con firma electrónica (`Quipux`) y mensajería institucional alojados externamente. | Secretaría General / TIC | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |
| **ACT-07** | Servidores | Servidores Institucionales (Aplicaciones, Archivos y Respaldos) | Infraestructura de servidores físicos/virtualizados modelada en el cuarto técnico del Palacio Municipal (Calle 16 de Octubre). | Dirección Administrativa (TIC) | 4 | 4 | 4 | **4,00** | **Crítico** | 🟣 |
| **ACT-08** | Redes LAN e inalámbricas | Red LAN Institucional (Router, Switches y Cableado) | Conectividad interna modelada que interconecta las direcciones del Palacio Municipal (Alcaldía, Concejo, Financiero, Planificación, Obras, etc.). | Dirección Administrativa (TIC) | 3 | 4 | 4 | **3,67** | **Crítico** | 🟣 |
| **ACT-09** | Redes LAN e inalámbricas | Red Inalámbrica Wi-Fi Municipal (Corporativa e Invitados) | Puntos de acceso inalámbricos modelados para movilidad interna, sala del Concejo y atención al público. | Dirección Administrativa (TIC) | 3 | 3 | 3 | **3,00** | **Alto** | 🟣 |
| **ACT-10** | Equipos informáticos | Estaciones de Trabajo (~85 PCs y ~10 portátiles) | Equipos de cómputo distribuidos en ventanillas de recaudación, oficinas administrativas, técnicas y despachos directivos. | Todas las Direcciones / TIC | 3 | 3 | 3 | **3,00** | **Alto** | 🟣 |
| **ACT-11** | Dispositivos móviles | Tablets, smartphones institucionales y equipos GPS de campo | Dispositivos modelados para levantamiento catastral, inspecciones de Obras Públicas, Comisaría y Gestión de Riesgos (Huamboya/Chiguaza). | Obras Públicas / Planificación / Comisaría | 3 | 3 | 2 | **2,67** | **Medio** | 🟣 |
| **ACT-12** | Información sensible | Archivo de Respaldos (`Backups`) y Actas del Concejo | Copias de seguridad de bases de datos, ordenanzas, resoluciones (LOTAIP Art. 24), contratos y registros históricos del Registro de la Propiedad. | Secretaría General / TIC | 4 | 4 | 4 | **4,00** | **Crítico** | 🟢🟣 |

---

## 3. Distribución Resumen por Criticidad CID

| Nivel de Criticidad | Cantidad | Porcentaje | Activos Clasificados |
| :--- | :---: | :---: | :--- |
| **Crítico** (`3,50 – 4,00`) | **8** | **66,7 %** | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-08`, `ACT-12` |
| **Alto** (`2,75 – 3,49`) | **3** | **25,0 %** | `ACT-04`, `ACT-09`, `ACT-10` |
| **Medio** (`2,00 – 2,74`) | **1** | **8,3 %** | `ACT-11` |
| **Bajo** (`1,00 – 1,99`) | **0** | **0,0 %** | Ninguno |
| **Total** | **12** | **100,0 %** | 100 % de las categorías exigidas en la Actividad 1.3 |
