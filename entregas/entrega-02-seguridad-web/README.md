# Entrega 02 — Seguridad para Sistemas Web

> **Tipo de entrega:** Parcial e incremental (se apoya en la Entrega 01)  
> **Unidad asociada:** Unidad 2 — Seguridad en Sistemas Web  
> **Fases de la guía cubiertas:** Fase 4 (4.1–4.7)  
> **Estado:** Pendiente

---

## 1. Objetivo de esta etapa

Analizar la seguridad de la **aplicación web** asociada a la organización definida en la Entrega 01, modelando su arquitectura, superficie de ataque, vulnerabilidades críticas (referencia **OWASP**), revisión práctica en entorno controlado y propuesta de controles de desarrollo seguro.

---

## 2. Insumos que se heredan de la Entrega 01

- Contexto organizacional, roles de usuarios y necesidades de protección.
- Activo de aplicación web y sistemas de autenticación del inventario inicial.
- Riesgos de servicios web y credenciales priorizados en la matriz de riesgos.

---

## 3. Alcance técnico (actividades de la guía)

### Fase 4: Seguridad para sistemas web
- **4.1** Definir en detalle el escenario de aplicación web de la organización (portal institucional, sistema de citas/matrículas, tienda en línea, intranet, panel administrativo, API, etc.).
- **4.2** Describir y diagramar la **arquitectura web propuesta**: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), HTTPS y roles de usuarios.
- **4.3** Mapear la **superficie de ataque**: formularios de login/registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4** Analizar vulnerabilidades críticas con base en **OWASP**: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5** Configurar y utilizar un **entorno de práctica controlado** (**OWASP Juice Shop**, **DVWA**, **WebGoat** o equivalente) exclusivamente con fines académicos.
- **4.6** Ejecutar una **revisión básica de seguridad** usando **OWASP ZAP**, **Burp Suite Community**, herramientas del navegador o listas de verificación manuales, documentando capturas de pantalla y explicación general de hallazgos (nunca sobre sistemas reales no autorizados).
- **4.7** Proponer **controles de desarrollo seguro**: validación de entradas, consultas preparadas, autenticación robusta, gestión segura de sesiones, control de roles y permisos, protección de cookies (`HttpOnly`, `Secure`, `SameSite`), HTTPS/TLS, manejo seguro de errores, registro/monitoreo y protección de API.

---

## 4. Entregables y organización de esta carpeta

| Subcarpeta | Qué guardar aquí |
| --- | --- |
| `documento/` | **Documento de Avance #02** (actualización incremental del informe UEA incorporando la Fase 4, resultados de laboratorio web, actualización de conclusiones y nuevas referencias APA 7ma. ed.). |
| `evidencias/` | Diagrama de arquitectura web, mapa de superficie de ataque, capturas de OWASP ZAP / Burp / DevTools sobre el laboratorio controlado y checklist OWASP. |
| `guion-video/` | **Guion de video #02** enfocado en explicar la arquitectura web, los hallazgos del laboratorio controlado y los controles de desarrollo seguro. |
| `presentacion/` | **Presentación Marp #02** para exponer el análisis y resultados de seguridad web. |

---

## 5. Qué se hereda a la Entrega 03

La Entrega 03 retomará:
- El modelo de datos y la capa de persistencia conectados a la aplicación web.
- Los riesgos de inyección, exposición de datos sensibles y gestión de credenciales para profundizarlos a nivel de motor de base de datos.

---

## 6. Checklist de verificación

- [ ] Escenario y arquitectura web definidos y diagramados.
- [ ] Superficie de ataque y análisis de vulnerabilidades OWASP documentados.
- [ ] Revisión en entorno controlado ejecutada con evidencias claras (capturas).
- [ ] Controles de desarrollo seguro propuestos y vinculados a los riesgos.
- [ ] Documento de Avance #02 redactado en formato UEA (incremental).
- [ ] Guion de video #02 preparado.
- [ ] Diapositivas #02 generadas y revisadas.
