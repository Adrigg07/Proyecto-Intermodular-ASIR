# Automatización, Monitorización y Recuperación (DevOps / SRE)

> **Nota:** Planteamiento inicial con líneas de diseño y arquitectura base para el bloque de DevOps / SRE (pendiente de definición final y validación en el entorno).

---

## 📋 Checklist de objetivos

- [ ] Desarrollo de Playbooks de Ansible para aprovisionar las máquinas de forma automatizada.
- [ ] Despliegue de la pila de monitorización (Prometheus + Node Exporter + Grafana).
- [ ] Creación de dashboards visuales de consumo (CPU, RAM, I/O de disco y tráfico de red).
- [ ] Sistema de alertas automáticas (vía bot de Telegram o webhook de Discord).
- [ ] Plan de Recuperación ante Desastres (DRP): configuración de copias de seguridad automáticas con Restic o Borg y pruebas de restauración.

---

## 💡 Ideas de solución (borrador inicial)

### 1. Playbooks de Ansible para aprovisionamiento
* **Inventario segmentado:** Agrupar los hosts por función o rol (aplicación/web, bases de datos, infraestructura interna y monitorización).
* **Roles modulares y reutilizables:** Separar las tareas en bloques independientes (configuración base del SO, paquetes/dependencias, gestión de usuarios/SSH y *hardening* inicial).
* **Gestión de variables y secretos:** Centralizar parámetros por entorno en `group_vars` / `host_vars` y utilizar `ansible-vault` para credenciales o claves sensibles.

### 2. Pila de monitorización (`Prometheus` + `Node Exporter` + `Grafana`)
* **Recolección en nodos:** Desplegar **Node Exporter** (automatizado vía Ansible) en cada máquina objetivo para exponer métricas del sistema.
* **Almacenamiento y scraping:** Configurar **Prometheus** con *targets* etiquetados por rol y entorno para facilitar el filtrado.
* **Visualización:** Conectar **Grafana** a Prometheus como *data source* principal y organizar los paneles por capas de infraestructura y servicio.

### 3. Dashboards visuales de consumo
* **CPU:** Uso porcentual total, desglose (`user`, `system`, `iowait`) y *load average*.
* **RAM:** Memoria utilizada, disponible, caché/buffers y uso de *swap*.
* **I/O de disco:** Tasa de lectura/escritura (MB/s e IOPS), tiempos de espera y porcentaje de ocupación en particiones críticas.
* **Tráfico de red:** Ancho de banda entrante/saliente por interfaz, paquetes descartados o errores y estado de conectividad.

### 4. Sistema de alertas automáticas (`Telegram` / `Discord`)
* **Definición de reglas y umbrales:** Establecer condiciones sostenidas en el tiempo (ej. caída de nodo, espacio en disco crítico, saturación prolongada de CPU/RAM) para evitar falsos positivos por picos puntuales.
* **Enrutamiento de notificaciones:** Integrar **Alertmanager** (o las alertas nativas de Grafana) con un **bot de Telegram** o **webhook de Discord**, detallando en cada aviso el host afectado, la métrica disparada y su estado (`firing` / `resolved`).

### 5. Plan de Recuperación ante Desastres (DRP)
* **Herramienta de respaldo:** Evaluar **Restic** o **Borg** según el repositorio de destino, aprovechando deduplicación, compresión y cifrado en reposo.
* **Alcance y retención:** Definir rutas críticas, volcados consistentes de bases de datos, frecuencia de ejecución (ej. tareas programadas con `cron` o `systemd timers`) y políticas de limpieza (`forget` / `prune`).
* **Validación mediante simulacros:** Documentar y ejecutar pruebas periódicas de restauración en un entorno aislado para verificar la integridad de los datos y medir tiempos reales de recuperación (**RTO** / **RPO**).