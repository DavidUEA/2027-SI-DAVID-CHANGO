# Entrega 04 — Seguridad en Redes LAN/Inalámbricas, Tráfico, Propuesta Integral y Presentación Final

> **Tipo de entrega:** Entrega final consolidada (integra las Entregas 01, 02 y 03)  
> **Unidad asociada:** Unidad 4 — Seguridad en Redes LAN e Inalámbricas + Integración total  
> **Fases de la guía cubiertas:** Fase 6 (6.1–6.6), Fase 7 (7.1–7.5), Fase 8 (8.1–8.4) y Fase 9 (9.1–9.3)  
> **Plazo de referencia:** Cierre semana 15 / Entrega final semana 16 (Moodle UEA)  
> **Estado:** Pendiente

---

## 1. Objetivo de esta etapa

Completar la dimensión de **seguridad en redes LAN e inalámbricas** y el **análisis de tráfico y monitoreo**, integrar todos los avances previos en una **propuesta integral de seguridad informática**, y consolidar los entregables oficiales finales: **Informe Final en formato UEA**, **Anexos completos** y **Video/Exposición virtual de 10 a 15 minutos**.

---

## 2. Insumos que se consolidan de las Entregas 01, 02 y 03

- **Entrega 01:** Caracterización organizacional, inventario CIA, estándares y matriz de riesgos.
- **Entrega 02:** Arquitectura web, análisis OWASP, evidencias de revisión y controles de desarrollo seguro.
- **Entrega 03:** Modelo de BD, control de acceso RBAC, prevención de SQLi, respaldos y hardening.

---

## 3. Alcance técnico (actividades de la guía)

### Fase 6: Seguridad en redes LAN e inalámbricas
- **6.1 – 6.2** Diseñar o simular la red LAN de la organización (**Cisco Packet Tracer**, GNS3, EVE-NG o Draw.io) incluyendo router, switch, equipos finales, servidor(es), punto de acceso inalámbrico, segmentos/VLAN, firewall o reglas de filtrado y conexión simulada a internet.
- **6.3** Identificar amenazas LAN (acceso no autorizado, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, configuraciones por defecto, propagación de malware, etc.).
- **6.4** Proponer o aplicar controles LAN: segmentación mediante VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, port security, monitoreo de tráfico, registro de eventos y hardening.
- **6.5** Diseñar/analizar la red inalámbrica segura: SSID, autenticación, **WPA2/WPA3**, contraseña robusta, red de invitados separada, ubicación de APs, control de cobertura, actualización de firmware y desactivación de funciones inseguras.
- **6.6** Comparar configuraciones Wi-Fi **inseguras vs. seguras** (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1 – 7.2** Capturar y analizar tráfico básico en entorno propio/simulado/autorizado (**Wireshark**, simulador o logs): **ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP**, tráfico de autenticación y pruebas internas.
- **7.3** Interpretar resultados: IP origen/destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4 – 7.5** Complementar cuando sea posible con monitoreo/logs (**Wazuh**, registros del SO, servidor web o BD) y documentar capturas claras con explicación técnica.

### Fase 8: Propuesta integral de seguridad informática
- **8.1 – 8.2** Integrar en una propuesta unificada: escenario, inventario de activos, matriz de riesgos, controles (físicos, lógicos, web, BD, LAN, inalámbricos), políticas básicas, monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes.
- **8.3** Elaborar el **diagrama final de la solución de seguridad propuesta** resaltando los controles incorporados.
- **8.4** Justificar cómo la propuesta contribuye a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios.

### Fase 9: Presentación final del proyecto
- **9.1** Consolidar el **Informe Final** en el formato oficial de la UEA (Introducción con citas ≤ 5 años, Desarrollo completo, Resultados, Conclusiones, Bibliografía APA 7ma. ed. y Anexos).
- **9.2** Preparar y grabar el **video o exposición virtual de 10 a 15 minutos** cubriendo los 9 puntos exigidos por la guía.
- **9.3** Reunir los **anexos** (diagramas, capturas, matrices, tablas de controles, evidencias de simuladores/análisis y enlace al video con permisos habilitados).

---

## 4. Entregables y organización de esta carpeta

| Subcarpeta | Qué guardar aquí |
| --- | --- |
| `documento/` | **Informe Final Consolidado (Formato UEA)** que unifica los 4 avances + anexos estructurados y enlace al video. |
| `evidencias/` | Archivos de simulación de red (`.pkt` u otros), tabla comparativa Wi-Fi, capturas de Wireshark/logs, matriz de análisis de paquetes y **diagrama final integral de seguridad**. |
| `guion-video/` | **Guion del Video Final (10 a 15 minutos)** con distribución exacta de tiempos para cubrir los 9 temas obligatorios de la sección 9.2. |
| `presentacion/` | **Presentación Final Consolidada (Marp)** para la exposición/grabación del proyecto completo. |

---

## 5. Checklist de verificación final

- [ ] Topología LAN e inalámbrica simulada/diseñada con controles de seguridad.
- [ ] Comparativa de configuraciones inalámbricas inseguras vs. seguras completa.
- [ ] Capturas e interpretación técnica de tráfico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP) y logs.
- [ ] Propuesta integral y diagrama final de la solución elaborados.
- [ ] Informe Final consolidado en formato UEA con normas APA 7ma. ed. (fuentes ≤ 5 años).
- [ ] Anexos completos y organizados.
- [ ] Guion del video final (10–15 min) listo y ensayado.
- [ ] Diapositivas finales listas.
- [ ] Video grabado y enlace verificado con permisos de acceso habilitados para Moodle.
