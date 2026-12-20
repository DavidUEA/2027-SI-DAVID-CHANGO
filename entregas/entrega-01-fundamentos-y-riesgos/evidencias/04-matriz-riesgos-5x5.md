# Evidencia 04 — Matriz de Riesgos 5×5, Mapa de Calor y Hoja de Ruta Priorizada

**Entidad de referencia:** GAD Municipal del Cantón Huamboya (Morona Santiago, Ecuador)  
**Alcance:** Actividades **3.1, 3.2, 3.3 y 3.4** de la Guía de Prácticas #01  
**Procedencia:** ⚪ Metodología 5×5 (`P × I`) aplicada al escenario 🟢🟣 del GAD Huamboya.

---

## 1. Escala 5×5 y Umbrales de Clasificación

El nivel de riesgo inherente se determina como $\text{NR} = \text{Probabilidad (1–5)} \times \text{Impacto (1–5)}$:

| Rango (`P × I`) | Nivel de Riesgo | Prioridad | Ventana de Atención | Tipo de Respuesta |
| :---: | :--- | :--- | :---: | :--- |
| **15 – 25** | 🔴 **Crítico** | **P1 — Atención inmediata** | `0 – 30 días` | Controles preventivos urgentes y mitigación directa obligatoria. |
| **10 – 14** | 🟠 **Alto** | **P2 — Corto plazo** | `1 – 3 meses` | Controles preventivos y correctivos planificados. |
| **5 – 9** | 🟡 **Medio** | **P3 — Mediano plazo** | `3 – 6 meses` | Endurecimiento progresivo, `MDM` y monitoreo continuo. |
| **1 – 4** | 🟢 **Bajo** | **P4 — Monitoreo** | Revisión anual | Aceptación controlada con seguimiento de bitácoras. |

---

## 2. Mapa de Calor 5×5 (Distribución de los 12 Riesgos)

| Probabilidad \ Impacto | **1 — Muy Bajo** | **2 — Bajo** | **3 — Medio** | **4 — Alto** | **5 — Muy Alto** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 — Muy Alta** | 🟢 `5` | 🟡 `10` | 🔴 `15` | 🔴 `20` · **`R-02`** | 🔴 `25` |
| **4 — Alta** | 🟢 `4` | 🟡 `8` | 🟠 `12` · **`R-06`, `R-07`, `R-09`** | 🔴 `16` · **`R-04`, `R-05`** | 🔴 `20` · **`R-01`, `R-03`** |
| **3 — Media** | 🟢 `3` | 🟡 `6` · **`R-12`** | 🟡 `9` · **`R-11`** | 🟠 `12` · **`R-08`, `R-10`** | 🔴 `15` |
| **2 — Baja** | 🟢 `2` | 🟢 `4` | 🟡 `6` | 🟡 `8` | 🟠 `10` |
| **1 — Muy Baja** | 🟢 `1` | 🟢 `2` | 🟢 `3` | 🟢 `4` | 🟡 `5` |

> **Riesgo más crítico destacado (`R-01`, `P=4 × I=5 = 20`):** Ransomware sobre servidores y respaldos institucionales. Aunque empata en puntuación (`20`) con `R-02` (Phishing/Credenciales) y `R-03` (Ataque a BD), se prioriza como el escenario más severo por su capacidad de paralizar simultáneamente todas las direcciones del GAD y destruir copias de seguridad no aisladas.

---

## 3. Matriz de Riesgos 5×5 Completa (12 Riesgos)

| ID | Activo Afectado | Amenaza (Guía 3.1) | Perfil de Atacante (Guía 3.2) | Vulnerabilidad | P | I | NR | Nivel | Prioridad | Tipo de Control | Medida de Tratamiento Recomendada |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| **R-01** | `ACT-07 / ACT-12` Servidores y Respaldos | Malware / Ransomware destructivo | Ciberdelincuente | Red plana sin `VLAN`, respaldos conectados a la misma LAN y sin `EDR` ni parches críticos. | 4 | 5 | **20** | 🔴 Crítico | **P1 — Inmediata** | Preventivo y Correctivo | Respaldos **3-2-1** inmutables/offline (`CTRL-03`), `EDR` (`CTRL-04`), `VLAN` (`CTRL-09`) y parcheo (`CTRL-05`). |
| **R-02** | `ACT-03 / ACT-06` Identidad, `Webmail` y `Quipux` | Phishing y robo de credenciales | Ciberdelincuente / Atacante externo | Ausencia de `MFA`, contraseñas débiles y falta de capacitación continua en ingeniería social. | 5 | 4 | **20** | 🔴 Crítico | **P1 — Inmediata** | Preventivo | `MFA` obligatorio (`CTRL-06`), `SPF/DKIM/DMARC` (`CTRL-10`) y simulacros anti-phishing (`CTRL-07`). |
| **R-03** | `ACT-01 / ACT-05` BD Central y `Global GAD` / `SIGAI` | Ataques a bases de datos (`SQLi` / acceso) | Atacante externo / Interno malintencionado | Privilegios excesivos en cuentas de BD, validaciones insuficientes y ausencia de cifrado en reposo. | 4 | 5 | **20** | 🔴 Crítico | **P1 — Inmediata** | Preventivo y Detectivo | Mínimo privilegio `RBAC` (`CTRL-07`), consultas preparadas, cifrado (`CTRL-10`) y auditoría (`CTRL-08`). |
| **R-04** | `ACT-02` Datos Personales y Nómina (`LOPDP`) | Pérdida o fuga de información sensible | Interno negligente / Interno malintencionado | Almacenamiento disperso en PCs locales, puertos `USB` abiertos y falta de clasificación de datos. | 4 | 4 | **16** | 🔴 Crítico | **P1 — Inmediata** | Preventivo y Monitoreo | Repositorios centralizados con `RBAC`, restricción `USB` (`CTRL-07`) y cifrado conforme a `LOPDP` (`CTRL-10`). |
| **R-05** | `ACT-08` Red LAN Institucional | Accesos no controlados y propagación lateral | Interno negligente / Actor oportunista | Falta de segmentación `VLAN`, puertos abiertos al público y tráfico interno no monitoreado. | 4 | 4 | **16** | 🔴 Crítico | **P1 — Inmediata** | Preventivo y Monitoreo | Segmentación `VLAN 10–50`, `Port Security`, `ACL` (`CTRL-09`) y monitoreo centralizado (`CTRL-08`). |
| **R-06** | `ACT-04` Portal Web (`huamboya.gob.ec`) | Ataques a servicios web (`XSS` / defacement) | Bot automatizado / Atacante externo | CMS/plugins desactualizados, ausencia de `WAF` y cabeceras HTTP de seguridad incompletas. | 4 | 3 | **12** | 🟠 Alto | **P2 — Corto plazo** | Preventivo y Correctivo | Parcheo mensual (`CTRL-05`), `WAF` en `DMZ` (`CTRL-09`), `HTTPS/HSTS` (`CTRL-10`) y respaldos diarios. |
| **R-07** | `ACT-09` Red Wi-Fi Municipal | Interceptación inalámbrica e intrusión | Actor oportunista / Atacante externo | Red de invitados no aislada, contraseñas compartidas sin rotación o `WPS` habilitado. | 4 | 3 | **12** | 🟠 Alto | **P2 — Corto plazo** | Preventivo | SSID Corporativo (`WPA2/WPA3`), `VLAN` de Invitados aislada, desactivar `WPS` y control de señal (`CTRL-09`). |
| **R-08** | `ACT-05 / ACT-03` `Global GAD` y Cuentas | Accesos no autorizados / cuentas huérfanas | Interno malintencionado | Falta de sincronización inmediata entre bajas de Talento Humano y revocación de cuentas en TIC. | 3 | 4 | **12** | 🟠 Alto | **P2 — Corto plazo** | Preventivo y Monitoreo | Procedimiento formal alta/baja con Talento Humano, revisión trimestral (`CTRL-07`) y logs (`CTRL-08`). |
| **R-09** | `ACT-10` Estaciones de Trabajo | Errores humanos y fallas de configuración | Interno negligente | Usuarios con privilegios de administrador local y software no autorizado/desactualizado. | 4 | 3 | **12** | 🟠 Alto | **P2 — Corto plazo** | Preventivo y Correctivo | Retirar admin local (`CTRL-07`), `EDR` (`CTRL-04`), estandarización y parches automáticos (`CTRL-05`). |
| **R-10** | `ACT-07` Servidores (Palacio Municipal) | Fallas eléctricas/ambientales y acceso físico | Interno negligente / Factores ambientales | Cuarto técnico sin control biométrico/bitácora y autonomía `UPS` insuficiente en zona amazónica. | 3 | 4 | **12** | 🟠 Alto | **P2 — Corto plazo** | Preventivo y Correctivo | Control biométrico/bitácora (`CTRL-01`), `UPS` con regulación eléctrica y sensores ambientales (`CTRL-02`). |
| **R-11** | `ACT-11` Dispositivos Móviles de Campo | Pérdida o robo físico en territorio | Actor oportunista | Equipos sin cifrado de almacenamiento, sin PIN robusto ni borrado remoto (`MDM`). | 3 | 3 | **9** | 🟡 Medio | **P3 — Mediano plazo** | Preventivo y Correctivo | Cifrado de disco (`CTRL-10`), PIN/biometría, gestión `MDM` con borrado remoto y acceso vía `VPN`. |
| **R-12** | `ACT-04 / ACT-08` Portal Web y Red | Ingeniería social / escaneo masivo y `DoS` menor | Bot automatizado / Competidor desleal | Ausencia de `rate limiting` y falta de alertas tempranas de tráfico o disponibilidad. | 3 | 2 | **6** | 🟡 Medio | **P3 — Mediano plazo** | Monitoreo y Preventivo | `Rate limiting` en firewall/`WAF` (`CTRL-09`), recolección de logs `Wazuh` (`CTRL-08`) y alertas. |

---

## 4. Distribución Estadística y Hoja de Ruta Priorizada (Actividad 3.4)

| Prioridad | Nivel | Cantidad | Porcentaje | Riesgos | Horizonte | Acciones Clave de la Hoja de Ruta |
| :--- | :--- | :---: | :---: | :--- | :---: | :--- |
| **P1 — Inmediata** | 🔴 Crítico (`15–25`) | **5** | **41,7 %** | `R-01`, `R-02`, `R-03`, `R-04`, `R-05` | `0 – 30 días` | Desplegar respaldos `3-2-1` offline/inmutables, activar `MFA` obligatorio, aplicar `RBAC`/mínimo privilegio en BD, restringir puertos `USB` e iniciar segmentación `VLAN`. |
| **P2 — Corto plazo** | 🟠 Alto (`10–14`) | **5** | **41,7 %** | `R-06`, `R-07`, `R-08`, `R-09`, `R-10` | `1 – 3 meses` | Implementar `WAF` y parcheo mensual en `huamboya.gob.ec`, aislar Wi-Fi de Invitados (`WPA2/WPA3`), formalizar bajas con Talento Humano, retirar admin local y reforzar `UPS`/acceso físico. |
| **P3 — Mediano plazo** | 🟡 Medio (`5–9`) | **2** | **16,6 %** | `R-11`, `R-12` | `3 – 6 meses` | Implantar `MDM`/cifrado en dispositivos de campo, habilitar `rate limiting` y consolidar tablero de monitoreo continuo (`Wazuh`/logs). |
| **P4 — Monitoreo** | 🟢 Bajo (`1–4`) | **0** | **0,0 %** | — | Anual | Auditoría anual de cumplimiento (`ISO/IEC 27001`, `EGSI v3.0` y `LOPDP`). |
| **Total** | — | **12** | **100,0 %** | `10 de 12 (83,3 %) en P1 y P2` | — | Alimenta directamente las Entregas 02 (Web), 03 (BD) y 04 (Redes/Tráfico). |
