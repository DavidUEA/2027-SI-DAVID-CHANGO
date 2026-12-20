# Entrega 03 — Seguridad en Bases de Datos

> **Tipo de entrega:** Parcial e incremental (se apoya en las Entregas 01 y 02)  
> **Unidad asociada:** Unidad 3 — Seguridad en Bases de Datos  
> **Fases de la guía cubiertas:** Fase 5 (5.1–5.6)  
> **Estado:** Pendiente

---

## 1. Objetivo de esta etapa

Diseñar, implementar/demostrar y documentar los controles de seguridad para la **base de datos** que soporta a la organización y a su aplicación web, abarcando control de acceso por mínimo privilegio, prevención de inyección SQL, respaldos, recuperación, auditoría, cifrado y hardening.

---

## 2. Insumos que se heredan de las Entregas 01 y 02

- Activos de información sensible y matriz de riesgos (Entrega 01).
- Arquitectura de la aplicación web, roles de usuarios y capa de conexión a BD (Entrega 02).

---

## 3. Alcance técnico (actividades de la guía)

### Fase 5: Seguridad en bases de datos
- **5.1** Definir la base de datos del escenario organizacional (tablas/entidades principales: usuarios, clientes/estudiantes, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificar activos, amenazas y riesgos específicos de la BD: información sensible, credenciales, datos personales, registros financieros/académicos, historiales/transacciones y configuraciones críticas.
- **5.3** Diseñar un **esquema de control de acceso (RBAC)**: usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio; restricción de permisos innecesarios.
- **5.4** Implementar o describir controles básicos en **MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin**:
  - Creación de usuarios y contraseñas seguras.
  - Asignación (`GRANT`) y revocación (`REVOKE`) de privilegios.
  - Copias de seguridad (backup) y prueba de restauración básica.
  - Registro de accesos o auditoría.
- **5.5** Analizar el riesgo de **Inyección SQL** desde un enfoque preventivo: explicación conceptual + medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6** Proponer **controles avanzados de protección**: cifrado de datos sensibles (en reposo y tránsito), integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes (desarrollo vs. producción).

---

## 4. Entregables y organización de esta carpeta

| Subcarpeta | Qué guardar aquí |
| --- | --- |
| `documento/` | **Documento de Avance #03** (actualización incremental del informe UEA integrando la Fase 5, resultados de pruebas en BD, conclusiones parciales y bibliografía APA 7ma. ed.). |
| `evidencias/` | Diagrama ER / modelo de BD, scripts SQL (usuarios, roles, permisos, consultas preparadas, backup/restore), capturas de ejecución y tabla de controles de BD. |
| `guion-video/` | **Guion de video #03** para presentar el esquema de control de acceso, la prevención de SQL Injection y las pruebas de respaldo/auditoría. |
| `presentacion/` | **Presentación Marp #03** para exponer el avance de seguridad en bases de datos. |

---

## 5. Qué se hereda a la Entrega 04

La Entrega 04 integrará:
- El servidor de base de datos y el servidor web dentro de la topología de red segmentada (VLAN / DMZ / reglas de firewall).
- Los controles de BD dentro de la propuesta integral de seguridad y el informe final consolidado.

---

## 6. Checklist de verificación

- [ ] Base de datos del escenario modelada y alineada a la app web.
- [ ] Activos, amenazas y riesgos de BD identificados.
- [ ] Esquema de roles y mínimo privilegio diseñado.
- [ ] Controles básicos implementados o demostrados con scripts y capturas (usuarios, privilegios, backup/restore, auditoría).
- [ ] Análisis preventivo de Inyección SQL y controles avanzados documentados.
- [ ] Documento de Avance #03 redactado en formato UEA (incremental).
- [ ] Guion de video #03 preparado.
- [ ] Diapositivas #03 generadas y revisadas.
