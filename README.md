# Seguridad Informática — Guía de Prácticas #01 (UEA)

Repositorio de trabajo para el desarrollo de la **Guía de Prácticas #01** del Componente Práctico - Experimental de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`), carrera de Ingeniería en Telecomunicaciones e Informática, Universidad Estatal Amazónica (UEA).

> **Estado actual del proyecto:** Análisis de la guía completado. **Aún no se ha ejecutado ninguna fase** — pendiente de definir la organización (real o ficticia) sobre la cual se trabajará todo el esquema de seguridad.

---

## 1. Datos generales de la práctica

| Campo | Detalle |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — Componente Práctico - Experimental |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas Experimentales de Escritorio |
| **Duración estimada** | 32 horas |
| **Modalidad** | Individual o grupal (máximo 3 integrantes) |
| **Cobertura** | Integración progresiva de todas las unidades de la asignatura (semanas 1 a 15) |
| **Entrega final** | Fin de la **semana 16** en el Aula Virtual (Moodle): Informe en formato UEA + Video/exposición virtual (10–15 min) |

### Objetivo general
Integrar en un caso organizacional controlado los fundamentos de seguridad informática, la gestión de riesgos, la seguridad en aplicaciones web, la seguridad en bases de datos y la seguridad en redes LAN e inalámbricas, respaldado por diagramas, matrices, laboratorios/simulaciones, análisis de tráfico y una propuesta integral de seguridad.

### Consideración ética y legal obligatoria
Todas las pruebas, revisiones, simulaciones y análisis de tráfico deben realizarse **exclusivamente en entornos controlados, académicos, propios o expresamente autorizados**. Está estrictamente prohibido escanear, atacar o intervenir sistemas reales sin autorización expresa.

---

## 2. Desglose de actividades a desarrollar (9 fases)

### Fase 1. Caracterización del entorno organizacional y activos de información
- **1.1** Seleccionar un entorno organizacional ficticio o realista (institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica).
- **1.2** Describir el contexto general: nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna/externa y necesidades de protección.
- **1.3** Identificar activos de información: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4** Clasificar los activos según su criticidad bajo criterios de **Confidencialidad, Integridad y Disponibilidad (CIA)**.
- **1.5** Elaborar un **diagrama general del entorno tecnológico** (usuarios, áreas, LAN, Wi-Fi, servidores, BD, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos).

### Fase 2. Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1** Aplicar al escenario los conceptos clave: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2** Relacionar el caso con modelos y estándares: **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST**, buenas prácticas de gestión de riesgos y políticas internas.
- **2.3** Identificar medidas de seguridad física y lógica: control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado.
- **2.4** Elaborar una **tabla relacional**: `Activo | Amenaza | Vulnerabilidad | Impacto | Control de seguridad recomendado`.

### Fase 3. Gestión del riesgo, amenazas y vulnerabilidades
- **3.1** Identificar amenazas internas y externas: malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2** Caracterizar perfiles de posibles atacantes: usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3** Construir una **matriz básica de riesgos**: `Activo afectado | Amenaza | Vulnerabilidad | Probabilidad | Impacto | Nivel de riesgo | Medida de tratamiento`.
- **3.4** Priorizar los riesgos justificando atención inmediata frente a controles preventivos, correctivos o de monitoreo.

### Fase 4. Seguridad para sistemas web
- **4.1** Definir el escenario de aplicación web de la organización (portal institucional, matrículas, tienda en línea, citas, intranet, panel administrativo, API o consulta de información).
- **4.2** Describir la arquitectura web: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), HTTPS y roles.
- **4.3** Identificar la superficie de ataque: formularios de inicio de sesión y registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión a base de datos.
- **4.4** Analizar vulnerabilidades críticas con base en **OWASP**: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5** Utilizar, si está disponible, un laboratorio controlado (**OWASP Juice Shop**, **DVWA**, **WebGoat** o equivalente) con fines estrictamente académicos.
- **4.6** Realizar una revisión básica de seguridad con **OWASP ZAP**, **Burp Suite Community**, herramientas del navegador o listas de verificación manuales, documentando capturas y hallazgos generales.
- **4.7** Proponer controles de desarrollo seguro: validación de entradas, consultas preparadas, autenticación, gestión de sesiones, roles/permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo y protección de API.

### Fase 5. Seguridad en bases de datos
- **5.1** Definir una base de datos alineada al escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificar activos, amenazas y riesgos: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3** Diseñar un esquema de control de acceso: usuarios administradores, operativos y de consulta; roles/privilegios; principio de mínimo privilegio; restricción de permisos innecesarios.
- **5.4** Implementar o describir controles básicos en **MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin**: creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5** Analizar el riesgo de **Inyección SQL** desde un enfoque preventivo (explicación conceptual + mitigaciones: validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo).
- **5.6** Proponer controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes (desarrollo/producción).

### Fase 6. Seguridad en redes LAN e inalámbricas
- **6.1** Diseñar o simular una red LAN básica (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- **6.2** Incluir en la topología: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3** Identificar amenazas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware.
- **6.4** Proponer o aplicar controles LAN: segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening.
- **6.5** Diseñar o analizar una red inalámbrica segura: SSID, autenticación, cifrado **WPA2/WPA3**, contraseña robusta, separación de red de invitados, ubicación de APs, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6** Comparar configuraciones inalámbricas **inseguras vs. seguras** (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Fase 7. Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1** Observar tráfico de red en un entorno propio, simulado o autorizado (Wireshark, herramientas del simulador o logs).
- **7.2** Capturar o analizar protocolos básicos: **ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP**, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- **7.3** Interpretar los paquetes observados: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4** Complementar, cuando sea posible, con revisión de logs o monitoreo (**Wazuh**, registros del SO, servidor web, logs de BD o equivalentes).
- **7.5** Documentar capturas de pantalla claras y explicación técnica de las evidencias.

### Fase 8. Propuesta integral de seguridad informática
- **8.1 – 8.2** Integrar todo el trabajo previo en una propuesta cohesiva que contenga:
  - Descripción del escenario e inventario básico de activos.
  - Matriz de riesgos.
  - Controles físicos, lógicos, para aplicación web, base de datos, red LAN y red inalámbrica.
  - Políticas básicas de seguridad.
  - Recomendaciones de monitoreo, respaldo y recuperación.
  - Plan básico de respuesta ante incidentes.
- **8.3** Elaborar un **diagrama final de la solución de seguridad propuesta** destacando los controles incorporados.
- **8.4** Justificar cómo la propuesta fortalece la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios.

### Fase 9. Presentación final del proyecto
- **9.1** Redactar el informe final en el formato oficial de la UEA.
- **9.2** Preparar un **video o exposición virtual de 10 a 15 minutos** cubriendo: escenario organizacional, activos, matriz de riesgos, seguridad web, seguridad en BD, diseño/simulación LAN e inalámbrica, evidencias de herramientas, propuesta integral y conclusiones.
- **9.3** Adjuntar los anexos completos (diagramas, capturas, matrices de riesgo, tablas de controles, evidencias de simuladores y análisis, y enlace del video con permisos habilitados).

---

## 3. Requisitos del informe (Formato UEA)

El informe final debe estructurarse siguiendo las orientaciones de la UEA:

1. **Introducción:** Fundamentación teórica (conceptualizaciones), antecedentes y justificación del tema, con citas bibliográficas de **máximo 5 años de antigüedad**.
2. **Desarrollo:** Escenarios donde se ejecutaron las actividades (escritorio/virtuales o instalaciones), ubicación, características y explicación de los procedimientos realizados.
3. **Resultados:** Resultados obtenidos en correspondencia directa con las actividades de la guía.
4. **Conclusiones:** Hallazgos más relevantes redactados de forma precisa, concisa y clara según el objetivo.
5. **Bibliografía:** Formato **Norma APA 7ma. Edición** (preferentemente fuentes con antigüedad ≤ 5 años; solo excepciones justificadas).
6. **Anexos:** Diagramas, capturas de pantalla, matrices, tablas de controles, evidencias de herramientas/simuladores y enlace al video.

---

## 4. Herramientas mencionadas en la guía

| Categoría | Herramientas sugeridas |
| --- | --- |
| **Diagramación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Seguridad web y laboratorios** | OWASP ZAP, Burp Suite Community, DevTools del navegador, OWASP Juice Shop, DVWA, WebGoat, Kali Linux |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Tráfico y monitoreo** | Wireshark, Wazuh, registros del SO, logs de servidor web y BD |

---

## 5. Plan de 4 entregas parciales e incrementales

El proyecto se desarrollará de forma progresiva en **4 entregas incrementales** alineadas con las unidades de la asignatura. Cada entrega cuenta con su propia carpeta y contempla 4 entregables constantes: **documento de avance (formato UEA)**, **evidencias técnicas**, **guion de video** y **diapositivas de presentación**.

| Entrega | Carpeta | Fases de la guía | Enfoque principal |
| --- | --- | --- | --- |
| **Entrega 01** | [`entrega-01-fundamentos-y-riesgos/`](./entrega-01-fundamentos-y-riesgos/README.md) | Fases 1, 2 y 3 | Caracterización organizacional, inventario CIA, fundamentos/estándares (ISO 27001/27002, NIST) y matriz de riesgos priorizada. |
| **Entrega 02** | [`entrega-02-seguridad-web/`](./entrega-02-seguridad-web/README.md) | Fase 4 | Arquitectura web, superficie de ataque, vulnerabilidades OWASP, revisión en entorno controlado y controles de desarrollo seguro. |
| **Entrega 03** | [`entrega-03-seguridad-bases-de-datos/`](./entrega-03-seguridad-bases-de-datos/README.md) | Fase 5 | Seguridad en bases de datos, control de acceso RBAC, mínimo privilegio, prevención de SQL Injection, respaldos y hardening. |
| **Entrega 04** | [`entrega-04-redes-integracion-final/`](./entrega-04-redes-integracion-final/README.md) | Fases 6, 7, 8 y 9 | Seguridad en redes LAN e inalámbricas, análisis de tráfico/logs, propuesta integral, informe final UEA, anexos y video final (10–15 min). |

---

## 6. Estructura actual del repositorio

```text
2027-SI-DAVID-CHANGO/
├── guia/                                  # Guía de Prácticas #01 en PDF
├── entrega-01-fundamentos-y-riesgos/      # Entrega 1 (Fases 1–3)
│   ├── README.md                          # Plan y checklist de la Entrega 1
│   ├── documento/                         # Documento de avance #01 (UEA)
│   ├── evidencias/                        # Diagramas, inventario y matrices
│   ├── guion/                             # Guion para video #01
│   └── diapositivas/                      # Diapositivas de presentación #01
├── entrega-02-seguridad-web/              # Entrega 2 (Fase 4)
│   ├── README.md                          # Plan y checklist de la Entrega 2
│   ├── documento/                         # Documento de avance #02 (UEA)
│   ├── evidencias/                        # Arquitectura web, capturas OWASP
│   ├── guion/                             # Guion para video #02
│   └── diapositivas/                      # Diapositivas de presentación #02
├── entrega-03-seguridad-bases-de-datos/   # Entrega 3 (Fase 5)
│   ├── README.md                          # Plan y checklist de la Entrega 3
│   ├── documento/                         # Documento de avance #03 (UEA)
│   ├── evidencias/                        # Modelo BD, scripts SQL, capturas
│   ├── guion/                             # Guion para video #03
│   └── diapositivas/                      # Diapositivas de presentación #03
├── entrega-04-redes-integracion-final/    # Entrega 4 Final (Fases 6–9)
│   ├── README.md                          # Plan y checklist de la Entrega 4
│   ├── documento/                         # Informe Final Consolidado (UEA)
│   ├── evidencias/                        # Topología LAN/Wi-Fi, Wireshark, diagrama final
│   ├── guion/                             # Guion del video final (10–15 min)
│   └── diapositivas/                      # Diapositivas finales del proyecto
└── README.md                              # Análisis general de la guía y hoja de ruta
```

---

## 7. Próximos pasos (checklist inicial)

- [ ] Guardar el archivo PDF de la guía dentro de la carpeta `guia/`.
- [ ] Definir la **organización real o ficticia** (sector, tamaño, departamentos, sistemas, red y necesidades de protección).
- [ ] Seleccionar el conjunto definitivo de herramientas para las fases prácticas (diagramación, laboratorio web, motor de BD, simulador de red y captura de tráfico).
- [ ] Iniciar la ejecución incremental comenzando por la **Entrega 01**.
