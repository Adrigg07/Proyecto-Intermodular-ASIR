# Modelo de Datos y Base de Datos - Vibe & Feast

En este apartado se recoge el diseno inicial de la base de datos del proyecto Vibe & Feast para la fase de analisis y diseno. El objetivo es organizar los datos del negocio de forma clara antes de instalar y configurar el gestor de base de datos en los servidores.

## 1. Modelo Entidad-Relacion (MER)

El modelo cubre la gestion de clientes, eventos (bodas, cumpleanos, conciertos y catering), menus, inventario de material, facturacion y usuarios internos.

### Entidades y atributos

* USUARIOS_SISTEMA: personal interno que accede al sistema segun su perfil.
  * id_usuario (PK)
  * nombre
  * email (unico)
  * password_hash
  * rol (admin, coordinador, cocina_logistica, direccion)
  * activo
  * fecha_creacion

* CLIENTES: datos de contacto y fiscales de quien contrata los servicios.
  * id_cliente (PK)
  * nombre_razon_social
  * nif_cif (unico)
  * telefono
  * email
  * direccion_fiscal
  * fecha_registro

* EVENTOS: entidad principal con los datos de cada evento o servicio de catering.
  * id_evento (PK)
  * id_cliente (FK)
  * id_coordinador (FK)
  * nombre_evento
  * tipo_evento (boda, cumpleanos, concierto, corporativo, otro)
  * fecha_inicio
  * fecha_fin
  * ubicacion
  * aforo_estimado
  * requiere_red_invitados
  * estado (presupuestado, confirmado, en_curso, finalizado, cancelado)
  * notas_operativas

* MENUS_CATERING: catalogo de menus y opciones de dieta disponibles.
  * id_menu (PK)
  * nombre_menu
  * descripcion
  * tipo_dieta (estandar, vegano, sin_gluten, infantil, vip)
  * precio_por_persona

* EVENTO_CATERING: indica que menus y cuantos comensales lleva cada evento.
  * id_detalle_catering (PK)
  * id_evento (FK)
  * id_menu (FK)
  * cantidad_comensales
  * observaciones_alergenos

* INVENTARIO_MATERIAL: material de sonido, iluminacion, mobiliario, cocina y equipos de red.
  * id_material (PK)
  * nombre_item
  * categoria (sonido_iluminacion, mobiliario, menaje_cocina, redes_moviles)
  * stock_total
  * estado_general (disponible, mantenimiento, baja)

* EVENTO_LOGISTICA: material asignado a cada evento y estado de entrega.
  * id_asignacion (PK)
  * id_evento (FK)
  * id_material (FK)
  * cantidad_asignada
  * estado_entrega (pendiente, cargado, en_evento, devuelto)

* PRESUPUESTOS_FACTURAS: control de importes, facturacion y estado de pago de cada evento.
  * id_factura (PK)
  * id_evento (FK, unico)
  * numero_factura (unico)
  * importe_base
  * iva_porcentaje
  * importe_total
  * estado_pago (pendiente_senal, senal_pagada, pagado_total, vencido)
  * fecha_emision

### Relaciones y cardinalidades

* CLIENTES (1:N) EVENTOS: un cliente puede contratar varios eventos y cada evento pertenece a un cliente.
* USUARIOS_SISTEMA (1:N) EVENTOS: un coordinador puede llevar varios eventos y cada evento tiene un coordinador asignado.
* EVENTOS (1:N) EVENTO_CATERING (N:1) MENUS_CATERING: un evento puede incluir varios menus y un menu puede pedirse en distintos eventos.
* EVENTOS (1:N) EVENTO_LOGISTICA (N:1) INVENTARIO_MATERIAL: un evento asigna varios materiales y un material se usa en distintos eventos.
* EVENTOS (1:1) PRESUPUESTOS_FACTURAS: cada evento tiene asociado su presupuesto y factura.

## 2. Modelo Relacional (3FN)

A partir del modelo anterior, las tablas quedan definidas con sus claves primarias (PK), claves foraneas (FK) y campos unicos para evitar duplicidades:

* USUARIOS_SISTEMA (id_usuario [PK], nombre, email [unico], password_hash, rol, activo, fecha_creacion)
* CLIENTES (id_cliente [PK], nombre_razon_social, nif_cif [unico], telefono, email, direccion_fiscal, fecha_registro)
* EVENTOS (id_evento [PK], id_cliente [FK -> CLIENTES.id_cliente], id_coordinador [FK -> USUARIOS_SISTEMA.id_usuario], nombre_evento, tipo_evento, fecha_inicio, fecha_fin, ubicacion, aforo_estimado, requiere_red_invitados, estado, notas_operativas)
* MENUS_CATERING (id_menu [PK], nombre_menu, descripcion, tipo_dieta, precio_por_persona)
* EVENTO_CATERING (id_detalle_catering [PK], id_evento [FK -> EVENTOS.id_evento], id_menu [FK -> MENUS_CATERING.id_menu], cantidad_comensales, observaciones_alergenos)
* INVENTARIO_MATERIAL (id_material [PK], nombre_item, categoria, stock_total, estado_general)
* EVENTO_LOGISTICA (id_asignacion [PK], id_evento [FK -> EVENTOS.id_evento], id_material [FK -> INVENTARIO_MATERIAL.id_material], cantidad_asignada, estado_entrega)
* PRESUPUESTOS_FACTURAS (id_factura [PK], id_evento [FK -> EVENTOS.id_evento, unico], numero_factura [unico], importe_base, iva_porcentaje, importe_total, estado_pago, fecha_emision)

## 3. Eleccion del SGBD y encaje en la red

Para este proyecto vamos a usar MariaDB (o PostgreSQL) sobre un servidor Linux dentro de la VLAN 40 (192.168.40.0/24).

- Motivo de la eleccion: es software libre, no tiene coste de licencias, soporta claves foraneas y transacciones para mantener la integridad de los datos y nos permite configurar replica en fases mas avanzadas.
- Red y acceso: la base de datos queda en la VLAN 40 de servidores. Solo tendran acceso los servicios internos que lo necesiten y la red de administracion, sin permitir conexiones directas desde la red de invitados.
- Etapas del trabajo: primero cerramos este diseno de datos; despues instalaremos el gestor en la VLAN 40, crearemos las tablas, aplicaremos medidas de seguridad (SSH, UFW, Fail2ban) y prepararemos la replica y el control de accesos centralizado.

## 4. Gestion de cambios en la base de datos

Para que todo el grupo trabaje sobre la misma estructura sin pisarse cambios, vamos a seguir estas pautas:

- Todos los scripts SQL se guardaran en una carpeta `/database` dentro del repositorio de GitHub.
- Los archivos iran numerados por orden de ejecucion (por ejemplo, `001_esquema_inicial.sql`, `002_datos_prueba.sql`, `003_cambios.sql`) para llevar un historial claro de cada modificacion.
- Antes de aplicar cualquier cambio en el servidor de la VLAN 40, cada miembro probara el script en su entorno local para comprobar que no da errores.
