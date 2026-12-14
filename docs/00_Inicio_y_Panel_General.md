# Vibe & Feast — Hub Central del Proyecto (PIMAS2)

> **Reto Tecnológico:** Diseño e Implementación de la Infraestructura IT y Servicios de Red para la empresa de eventos y catering **Vibe & Feast**.
> 
> 
> **Ciclo:** CFGS Administración de Sistemas Informáticos en Red (ASIR) — Proyecto Intermodular.
> 
> **Equipo:** 4 Integrantes
> 
> **Estado:** 🟡 En Planificación y Despliegue Fase 1
> 

---

## 1. Resumen Ejecutivo del Reto

Vibe & Feast es una compañía dedicada a la organización integral de eventos (bodas, cumpleaños particulares, festivales y conciertos de gran afluencia) complementados con servicios de catering de alta gama.

El objetivo del equipo es diseñar, virtualizar, configurar y documentar una infraestructura tecnológica completa, modular y redundante que resuelva los tres cuellos de botella de la empresa:

1. **Gestión centralizada de reservas y datos sensibles:** Alojamiento de contratos, presupuestos, fichas de clientes y menús especiales, con estricto control de acceso y cumplimiento normativo (RGPD).
2. **Segmentación y conectividad para eventos móviles:** Separación estricta entre el tráfico de gestión administrativa, el personal de catering/logística en campo y las redes Wi-Fi temporales para invitados o asistentes.
3. **Alta disponibilidad y continuidad operativa:** Tolerancia a fallos mediante copias de seguridad desatendidas (Cron + Tarball/VZDump) y pruebas de contingencia verificadas.

---

## 2. Navegación del Espacio de Trabajo en Notion

Haz clic en las subpáginas para acceder a las secciones de trabajo del equipo:

- 👥 **[[01_ROLES_Y_ASIGNACION_EQUIPO]]**: Reparto exacto de funciones para los 4 integrantes, responsabilidades y matriz RACI.
- 🌐 **[[02_ARQUITECTURA_TECNICA_Y_DISENO_RED]]**: Plan de direccionamiento IP, VLANs, topología lógica/física, hardware y servicios.
- 📋 **[[03_PLAN_DE_TRABAJO_SPRINTS_Y_KANBAN]]**: Cronograma en 4 Sprints, tablero de tareas To-Do/In Progress/Done y checklists.
- 📄 **[[04_PLANTILLA_MEMORIA_Y_CRITERIOS_ENTREGA]]**: Estructura de la memoria técnica oficial lista para redactar y defender.
- 💻 **[[05_SCRIPTS_Y_SNIPPETS_DE_CONFIGURACION]]**: Scripts listos para copiar (`monitor.sh`, `backup_web.sh`), cron y testing.

---

## 3. Objetivos Clave a Entregar

- [ ]  **Infraestructura Base:** Hipervisor Tipo 1 (Proxmox VE sobre VMware Workstation con virtualización anidada VT-x/AMD-V habilitada).
- [ ]  **Red y Segmentación:** Enrutamiento estático, cortafuegos y diseño de VLANs para aislar administración, servidores, logística y eventos.
- [ ]  **Servidores y Aplicaciones:** Despliegue de servidor web de gestión (LXC Debian + Apache2/Nginx) y almacenamiento seguro de documentación de eventos.
- [ ]  **Automatización & Scripting:** Scripts en Bash (`monitor.sh` para telemetría de CPU/RAM/Disco y `backup_web.sh` para rotación de copias).
- [ ]  **Panel Web Dinámico:** Dashboard en HTML5 + Bootstrap 5 generado automáticamente desde Bash para supervisión en tiempo real.
- [ ]  **Plan de Contingencia:** Pruebas documentadas de estrés de CPU, enrutamiento/latencia y recuperación ante desastres en menos de 5 minutos.
- [ ]  **Memoria Técnica y Presentación:** Documento PDF final con capturas, comandos comentados y defensa oral del equipo.

---

## 4. Normas de Convivencia y Control de Calidad del Grupo

1. **No se da por terminada una tarea sin pruebas:** Todo servicio o script debe probarse con captura de pantalla antes de marcarse como completado en el tablero.
2. **Estandarización de rutas y nombres:**
    - Hostname del Hipervisor: `pve.vibefeast.local` (o `pve.nexusguard.local` según prefiera el grupo)
    - Scripts del sistema: Siempre en `/opt/` con permisos `chmod 750` o `chmod 755`
    - Logs del sistema: Centralizados en `/var/log/vibefeast/` o `/var/log/nexus_backup.log`
3. **Repositorio común:** Subir scripts y snippets a un repositorio compartido (Git / GitHub / GitLab) o carpeta de drive compartida para evitar pisarse cambios.
4. **Reunión de sincronización semanal:** 15 minutos al inicio de cada sprint para revisar bloqueos y dependencias entre integrantes.
