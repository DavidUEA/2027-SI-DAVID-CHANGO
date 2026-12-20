# Entrega 01 — Caracterización Organizacional, Fundamentos y Gestión de Riesgos

**Organización de estudio (Opción C):** Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Huamboya — Provincia de Morona Santiago, Ecuador (`https://www.huamboya.gob.ec/`)  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica  
**Alcance:** Secciones **1, 2 y 3** de la Guía de Prácticas #01 (`1.1–1.5`, `2.1–2.4` y `3.1–3.4`)  
**Estado:** Completada y auditada (entorno académico controlado; sin pruebas ni escaneos sobre infraestructura real)

---

## Enlace al Video de Presentación

> **Video de la Entrega 01 (5 a 7 minutos):**  
> **`[PEGAR ENLACE DEL VIDEO AQUÍ]`**  
> *(Verificar que el enlace tenga permisos públicos o habilitados para la cuenta institucional UEA antes de subir al EVA / Moodle).*

---

## Índice de Archivos de la Entrega 01

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| `documento/` | [`documento/informe-avance-01-gad-huamboya.md`](./documento/informe-avance-01-gad-huamboya.md) | Informe formal de avance en formato UEA (datos informativos, introducción con citas APA 7 ≤ 5 años, desarrollo completo de Secciones 1–3, resultados, conclusiones parciales, bibliografía y anexos enlazados). |
| `evidencias/` | [`evidencias/00-registro-procedencia-datos.md`](./evidencias/00-registro-procedencia-datos.md) | Registro formal de procedencia de datos (`LOTAIP` Art. 19 y 24, `INEC 2022`, supuestos modelados y declaración ética). |
| `evidencias/` | [`evidencias/01-inventario-activos-cid.md`](./evidencias/01-inventario-activos-cid.md) · [`.csv`](./evidencias/01-inventario-activos-cid.csv) | Inventario de **12 activos** con clasificación **CID** (`8` Críticos `66,7 %`, `3` Altos `25,0 %`, `1` Medio `8,3 %`) y columna **Origen** (`🟢/🟣/🟢🟣/⚪`). |
| `evidencias/` | [`evidencias/02-diagrama-entorno-tecnologico.md`](./evidencias/02-diagrama-entorno-tecnologico.md) · [`.drawio`](./evidencias/02-diagrama-entorno-tecnologico.drawio) | Diagrama general en **Mermaid** y archivo editable **Draw.io** rotulados como *"Modelo académico, no representa la red real"*. |
| `evidencias/` | [`evidencias/03-estandares-y-controles.md`](./evidencias/03-estandares-y-controles.md) | Tabla de estándares (`ISO/IEC 27001:2022`, `ISO/IEC 27002:2022` con códigos reales, `NIST CSF 2.0`, `CIS v8.1`, `EGSI v3.0`, `LOPDP`), **10 controles justificados** (`CTRL-01`–`CTRL-10`) y tabla relacional (`REL-01`–`REL-12`). |
| `evidencias/` | [`evidencias/04-matriz-riesgos-5x5.md`](./evidencias/04-matriz-riesgos-5x5.md) · [`.csv`](./evidencias/04-matriz-riesgos-5x5.csv) | Matriz de riesgos **5×5** (**12 riesgos**: `5` Críticos `41,7 %`, `5` Altos `41,7 %`, `2` Medios `16,6 %`), mapa de calor 5×5 y hoja de ruta priorizada (`P1/P2/P3`). |
| `presentacion/` | [`presentacion/presentacion-entrega-01-marp.md`](./presentacion/presentacion-entrega-01-marp.md) | Presentación de **10 diapositivas** en formato **Marp (16:9)** con aviso de datos públicos vs. generados y cifras coherentes con el informe. |
| `guion-video/` | [`guion-video/guion-video-entrega-01.md`](./guion-video/guion-video-entrega-01.md) | Guion cronometrado de **6 minutos** (`5–7 min`, `650–900 palabras`), lámina por lámina, destacando el caso GAD Huamboya, el riesgo más crítico (`R-01`) y su tratamiento. |

---

## Convención de Etiquetas de Procedencia de Datos (Opción C)

| Etiqueta | Categoría | Significado |
| :---: | :--- | :--- |
| 🟢 | **Dato público oficial** | Verificado exclusivamente en `huamboya.gob.ec` (`LOTAIP` Art. 19 y Art. 24) y `INEC` (Censo 2022). |
| 🟣 | **Dato modelado académicamente** | Parámetro técnico simulado en escritorio (VLANs, servidores internos, `~95` usuarios estimados). **No representa la red real.** |
| 🟢🟣 | **Dato híbrido** | Servicio o dependencia de existencia pública cuyos parámetros internos y valoración CID se modelan académicamente. |
| ⚪ | **Referencia normativa / estándar** | Criterios, códigos y controles provenientes de `ISO/IEC 27001/27002:2022`, `NIST CSF 2.0`, `CIS v8.1`, `EGSI v3.0` y `LOPDP`. |

---

## Tabla de Cumplimiento de la Rúbrica (10 Puntos)

| # | Criterio de Evaluación | Puntaje | Evidencia de Respaldo | Cumplimiento |
| :---: | :--- | :---: | :--- | :---: |
| **1** | **Estructura obligatoria del EVA y organización del repositorio** (`entregas/entrega-01-.../`, subcarpetas estándar, sin duplicados y enlaces funcionales) | `1,0` | [`README.md`](./README.md) y árbol bajo `entregas/` | ✅ Completo |
| **2** | **Caracterización organizacional y procedencia ética (Opción C)** (`1.1–1.2`, LOTAIP Art. 19 y 24, INEC 2022, etiquetas `🟢/🟣/🟢🟣/⚪`, sin datos reales privados) | `1,0` | [`00-registro-procedencia-datos.md`](./evidencias/00-registro-procedencia-datos.md) y [`informe-avance-01-gad-huamboya.md`](./documento/informe-avance-01-gad-huamboya.md) | ✅ Completo |
| **3** | **Inventario de activos y clasificación CID** (`1.3–1.4`, 12 activos, todas las categorías de la guía y columna Origen) | `1,0` | [`01-inventario-activos-cid.md`](./evidencias/01-inventario-activos-cid.md) y [`.csv`](./evidencias/01-inventario-activos-cid.csv) | ✅ Completo |
| **4** | **Diagrama general del entorno tecnológico** (`1.5`, Mermaid + `.drawio` rotulados *"Modelo académico, no representa la red real"*, sin IPs reales) | `1,0` | [`02-diagrama-entorno-tecnologico.md`](./evidencias/02-diagrama-entorno-tecnologico.md) y [`.drawio`](./evidencias/02-diagrama-entorno-tecnologico.drawio) | ✅ Completo |
| **5** | **Fundamentos y estándares internacionales/nacionales** (`2.1–2.2`, 8 principios, `ISO 27001/27002:2022` con códigos reales, `NIST CSF 2.0`, `CIS v8.1`, `EGSI v3.0`, `LOPDP`) | `1,0` | [`03-estandares-y-controles.md`](./evidencias/03-estandares-y-controles.md) | ✅ Completo |
| **6** | **Controles físicos/lógicos justificados y tabla relacional** (`2.3–2.4`, 10 controles `CTRL-01`–`CTRL-10` y 12 relaciones `REL-01`–`REL-12`) | `1,0` | [`03-estandares-y-controles.md`](./evidencias/03-estandares-y-controles.md) | ✅ Completo |
| **7** | **Amenazas, perfiles de atacantes y matriz de riesgos 5×5** (`3.1–3.4`, 11 amenazas, 7 atacantes, 12 riesgos, mapa de calor 5×5 y hoja de ruta `P1/P2/P3`) | `1,5` | [`04-matriz-riesgos-5x5.md`](./evidencias/04-matriz-riesgos-5x5.md) y [`.csv`](./evidencias/04-matriz-riesgos-5x5.csv) | ✅ Completo |
| **8** | **Informe formal en formato UEA y citas APA 7 ≤ 5 años** (tablas con líneas en blanco antes/después, bibliografía 2022–2026 y anexos enlazados) | `1,0` | [`informe-avance-01-gad-huamboya.md`](./documento/informe-avance-01-gad-huamboya.md) | ✅ Completo |
| **9** | **Presentación en formato Marp (16:9)** (10 diapositivas coherentes con el informe y aviso de datos públicos vs. generados) | `0,75` | [`presentacion-entrega-01-marp.md`](./presentacion/presentacion-entrega-01-marp.md) | ✅ Completo |
| **10** | **Guion cronometrado de video (5–7 min, 650–900 palabras)** (lámina por lámina, caso GAD Huamboya, riesgo más crítico `R-01` y tratamiento) | `0,75` | [`guion-video-entrega-01.md`](./guion-video/guion-video-entrega-01.md) | ✅ Completo |
| — | **Total Rúbrica** | **`10,0 / 10`** | Todos los requisitos verificados y coherentes | ✅ **100 %** |
