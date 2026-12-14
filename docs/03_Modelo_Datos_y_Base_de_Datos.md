# Modelo de Datos y Base de Datos - Vibe & Feast

En este apartado se recoge el diseño de la base de datos del proyecto Vibe & Feast para la fase de análisis y diseño. El objetivo es organizar los datos del negocio de forma clara y completa antes de instalar y configurar el gestor de base de datos en la infraestructura de servidores.

## 1. Modelo Entidad-Relación (MER)

El modelo cubre la gestión de clientes, eventos (bodas, cumpleaños, conciertos y catering), menús, inventario de material propio, proveedores externos, asignación de personal, facturación, cobros y control de usuarios internos.

### Entidades y atributos

- USUARIOS_SISTEMA: personal interno que accede a las aplicaciones y herramientas del sistema según su rol.
  - id_usuario (PK)
  - nombre
  - apellidos
  - email (único)
  - password_hash
  - rol (admin, coordinador, cocina_logistica, administracion, direccion)
  - activo
  - fecha_creacion
  - ultimo_acceso

- CLIENTES: datos de contacto, fiscales y de facturación de quien contrata los servicios.
  - id_cliente (PK)
  - nombre_razon_social
  - nif_cif (único)
  - tipo_cliente (particular, empresa, organizacion)
  - telefono
  - email
  - direccion_fiscal
  - poblacion
  - codigo_postal
  - fecha_registro

- EVENTOS: entidad principal con los datos operativos y técnicos de cada evento o servicio de catering.
  - id_evento (PK)
  - id_cliente (FK)
  - id_coordinador (FK)
  - nombre_evento
  - tipo_evento (boda, cumpleaños, concierto, corporativo, catering_privado, otro)
  - fecha_inicio
  - fecha_fin
  - ubicacion
  - aforo_estimado
  - requiere_red_invitados
  - requiere_red_produccion
  - estado (borrador, presupuestado, confirmado, en_curso, finalizado, cancelado)
  - notas_operativas
  - fecha_creacion

- EVENTO_PERSONAL: asignación de personal interno a cada evento con su función y turno.
  - id_asignacion_personal (PK)
  - id_evento (FK)
  - id_usuario (FK)
  - funcion_evento (coordinador, jefe_cocina, camarero, tecnico_sonido_red, logistica)
  - hora_inicio
  - hora_fin
  - observaciones

- MENUS_CATERING: catálogo de menús y opciones de dieta disponibles.
  - id_menu (PK)
  - nombre_menu
  - descripcion
  - tipo_dieta (estandar, vegano, vegetariano, sin_gluten, infantil, vip)
  - precio_por_persona
  - activo

- EVENTO_CATERING: detalla qué menús, cuántos comensales y qué alergias o dietas lleva cada evento.
  - id_detalle_catering (PK)
  - id_evento (FK)
  - id_menu (FK)
  - cantidad_comensales
  - observaciones_alergenos
  - precio_unitario_aplicado

- INVENTARIO_MATERIAL: material propio de sonido, iluminación, mobiliario, cocina y equipos de red.
  - id_material (PK)
  - codigo_inventario (único)
  - nombre_item
  - categoria (sonido_iluminacion, mobiliario, menaje_cocina, redes_moviles, energia)
  - stock_total
  - estado_general (disponible, mantenimiento, baja)

- EVENTO_LOGISTICA: material propio asignado a cada evento, cantidades y control de entrega y devolución.
  - id_asignacion_material (PK)
  - id_evento (FK)
  - id_material (FK)
  - cantidad_asignada
  - estado_entrega (pendiente, preparado, en_transito, en_evento, devuelto, incidencia)
  - fecha_salida
  - fecha_devolucion
  - notas_incidencia

- PROVEEDORES_EXTERNOS: empresas o autónomos subcontratados (catering auxiliar, sonido, carpas, transporte, seguridad).
  - id_proveedor (PK)
  - nombre_comercial
  - cif_nif (único)
  - especialidad (catering, sonido_iluminacion, carpas_mobiliario, transporte, seguridad, otros)
  - telefono
  - email
  - activo

- EVENTO_PROVEEDORES: servicios subcontratados asignados a un evento y su coste acordado.
  - id_evento_proveedor (PK)
  - id_evento (FK)
  - id_proveedor (FK)
  - servicio_prestado
  - importe_acordado
  - estado_servicio (solicitado, confirmado, realizado, cancelado)

- PRESUPUESTOS_FACTURAS: control general de facturación e importes asociados a cada evento.
  - id_factura (PK)
  - id_evento (FK, único)
  - numero_factura (único)
  - importe_base
  - iva_porcentaje
  - importe_total
  - estado_pago (pendiente, senal_cobrada, pagado_parcial, pagado_total, vencido, anulado)
  - fecha_emision
  - fecha_vencimiento

- PAGOS_FACTURA: registro detallado de cada cobro o abono realizado sobre una factura (señal, pagos parciales, liquidación).
  - id_pago (PK)
  - id_factura (FK)
  - fecha_pago
  - importe_pagado
  - metodo_pago (transferencia, tarjeta, efectivo, domiciliacion)
  - referencia_operacion
  - notas

### Relaciones y cardinalidades

- CLIENTES (1:N) EVENTOS: un cliente puede contratar varios eventos; cada evento pertenece a un único cliente.
- USUARIOS_SISTEMA (1:N) EVENTOS: un usuario con rol de coordinador puede gestionar varios eventos; cada evento tiene asignado un coordinador principal.
- EVENTOS (1:N) EVENTO_PERSONAL (N:1) USUARIOS_SISTEMA: un evento puede contar con varios trabajadores asignados y un mismo usuario puede participar en varios eventos a lo largo del tiempo.
- EVENTOS (1:N) EVENTO_CATERING (N:1) MENUS_CATERING: un evento puede incluir varios menús o dietas y un menú puede solicitarse en distintos eventos.
- EVENTOS (1:N) EVENTO_LOGISTICA (N:1) INVENTARIO_MATERIAL: un evento puede reservar distintos artículos del inventario y un artículo puede asignarse a distintos eventos (en fechas distintas o según disponibilidad).
- EVENTOS (1:N) EVENTO_PROVEEDORES (N:1) PROVEEDORES_EXTERNOS: un evento puede contratar a varios proveedores externos y un proveedor puede trabajar en múltiples eventos.
- EVENTOS (1:1) PRESUPUESTOS_FACTURAS: cada evento tiene asociada su factura o presupuesto principal.
- PRESUPUESTOS_FACTURAS (1:N) PAGOS_FACTURA: una factura puede liquidarse mediante uno o varios pagos o abonos registrados con fecha e importe; cada cobro corresponde a una única factura.

## 2. Modelo Relacional (3FN)

Normalizando las entidades y resolviendo las relaciones N:M mediante tablas intermedias con atributos propios, el esquema en Tercera Forma Normal (3FN) queda definido así:

- USUARIOS_SISTEMA (id_usuario [PK], nombre, apellidos, email [único], password_hash, rol, activo, fecha_creacion, ultimo_acceso)
- CLIENTES (id_cliente [PK], nombre_razon_social, nif_cif [único], tipo_cliente, telefono, email, direccion_fiscal, poblacion, codigo_postal, fecha_registro)
- EVENTOS (id_evento [PK], id_cliente [FK -> CLIENTES.id_cliente], id_coordinador [FK -> USUARIOS_SISTEMA.id_usuario], nombre_evento, tipo_evento, fecha_inicio, fecha_fin, ubicacion, aforo_estimado, requiere_red_invitados, requiere_red_produccion, estado, notas_operativas, fecha_creacion)
- EVENTO_PERSONAL (id_asignacion_personal [PK], id_evento [FK -> EVENTOS.id_evento], id_usuario [FK -> USUARIOS_SISTEMA.id_usuario], funcion_evento, hora_inicio, hora_fin, observaciones)
- MENUS_CATERING (id_menu [PK], nombre_menu, descripcion, tipo_dieta, precio_por_persona, activo)
- EVENTO_CATERING (id_detalle_catering [PK], id_evento [FK -> EVENTOS.id_evento], id_menu [FK -> MENUS_CATERING.id_menu], cantidad_comensales, observaciones_alergenos, precio_unitario_aplicado)
- INVENTARIO_MATERIAL (id_material [PK], codigo_inventario [único], nombre_item, categoria, stock_total, estado_general)
- EVENTO_LOGISTICA (id_asignacion_material [PK], id_evento [FK -> EVENTOS.id_evento], id_material [FK -> INVENTARIO_MATERIAL.id_material], cantidad_asignada, estado_entrega, fecha_salida, fecha_devolucion, notas_incidencia)
- PROVEEDORES_EXTERNOS (id_proveedor [PK], nombre_comercial, cif_nif [único], especialidad, telefono, email, activo)
- EVENTO_PROVEEDORES (id_evento_proveedor [PK], id_evento [FK -> EVENTOS.id_evento], id_proveedor [FK -> PROVEEDORES_EXTERNOS.id_proveedor], servicio_prestado, importe_acordado, estado_servicio)
- PRESUPUESTOS_FACTURAS (id_factura [PK], id_evento [FK -> EVENTOS.id_evento, único], numero_factura [único], importe_base, iva_porcentaje, importe_total, estado_pago, fecha_emision, fecha_vencimiento)
- PAGOS_FACTURA (id_pago [PK], id_factura [FK -> PRESUPUESTOS_FACTURAS.id_factura], fecha_pago, importe_pagado, metodo_pago, referencia_operacion, notas)

## 3. Elección del SGBD y encaje en la red

Para este proyecto se utilizará MariaDB o PostgreSQL sobre un servidor Linux dentro de la VLAN 40 (192.168.40.0/24).

- Motivo de la elección: es software libre, no tiene coste de licencias, soporta claves foráneas, restricciones de integridad y transacciones (ACID) para evitar datos incoherentes en reservas, inventario y facturación, y permite configurar réplica en fases posteriores.
- Red y acceso: la base de datos queda en la VLAN 40 de servidores. Solo tendrán acceso los servicios internos autorizados y la red de administración, sin permitir conexiones directas desde la red de invitados ni desde redes no autorizadas.
- Etapas del trabajo: primero cerramos este diseño de datos; después instalaremos el gestor en la VLAN 40, crearemos las tablas y restricciones, aplicaremos medidas de seguridad en el sistema y en el servicio (SSH, UFW, Fail2ban, permisos mínimos por rol/usuario de BD) y prepararemos la réplica y el control de accesos centralizado.

## 4. Gestión de cambios en la base de datos

Para que todo el grupo trabaje sobre la misma estructura sin pisarse cambios, seguiremos estas pautas:

- Todos los scripts SQL se guardarán en una carpeta `/database` dentro del repositorio de GitHub.
- Los archivos irán numerados por orden de ejecución (por ejemplo, `001_esquema_inicial.sql`, `002_datos_prueba.sql`, `003_cambios.sql`) para llevar un historial claro de cada modificación.
- Antes de aplicar cualquier cambio en el servidor de la VLAN 40, cada miembro probará el script en su entorno local para comprobar que no da errores.
- 
