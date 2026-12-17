# ParguelaPlus Reparaciones (`parguela_reparaciones`)

Módulo personalizado de **Odoo 19.0** para el taller de reparaciones de **ParguelaPlus** (*Sistemas de Gestión Empresarial*, **CFGS DAM2**, **CPR Daniel Castelao**, curso 2026–2027). Proporciona el modelo `parguela.reparacion`, reglas de acceso para usuarios internos, la aplicación **Taller** (`Taller → Gestión → Reparaciones`) con vistas de lista, formulario y búsqueda (filtros y agrupación).

## 1. Hito 1. Entorno y esqueleto

### Bind mount en `docker-compose.yml`

![Bind mount en docker-compose.yml](capturas/Captura%20desde%202026-12-17%2009-19-25.png)

Se muestra la configuración de volúmenes del servicio `odoo` en `docker-compose.yml`, incluyendo el *bind mount* `./extra-addons:/mnt/extra-addons` y `./config:/etc/odoo`. De este modo, cualquier cambio guardado en el host queda reflejado dentro del contenedor de forma inmediata.

### Fichero `/etc/odoo/odoo.conf` dentro del contenedor

![Salida de cat /etc/odoo/odoo.conf dentro del contenedor](capturas/Captura%20desde%202026-12-17%2009-19-44.png)

Salida de `docker exec sxe-odoo-1 cat /etc/odoo/odoo.conf` dentro del contenedor. Se comprueba que Odoo lee la configuración personalizada con `addons_path = /mnt/extra-addons` y `data_dir = /var/lib/odoo`.

### Permisos y propietario de los ficheros (`ls -l`)

![Permisos y propietario de los ficheros en parguela_reparaciones](capturas/Captura%20desde%202026-12-17%2008-57-17.png)

Ejecución de `chmod -R 777` dentro del contenedor, `chown -R $USER:$USER` en el host y `ls -l extra-addons/parguela_reparaciones`. Todos los ficheros y carpetas del módulo pertenecen al usuario `dam26` para evitar problemas al editar o hacer *commit*.

### Módulo instalado y ventana de información

![Búsqueda del módulo en Aplicaciones](capturas/Captura%20desde%202026-12-17%2009-14-14.png)

![Ficha de información del módulo instalado](capturas/Captura%20desde%202026-12-17%2009-20-48.png)

Búsqueda del módulo `parguela_reparaciones` en **Aplicaciones** (sin el filtro por defecto) y apertura de su ficha de información. Se verifica que está activado en la base `taller_dev` bajo la categoría *Servicios* con versión `19.0.1.0.0` y licencia `LGPL-3`.

## 2. Hito 2. Modelo

### Tabla `parguela_reparacion` y columnas en pgAdmin

![Columnas de la tabla parguela_reparacion en pgAdmin](capturas/Captura%20desde%202026-12-17%2009-30-47.png)

En pgAdmin, dentro de la base `taller_dev` (`Schemas → public → Tables → parguela_reparacion → Columns`), se observan las 14 columnas generadas. Incluyen las cinco columnas automáticas de Odoo (`id`, `create_uid`, `write_uid`, `create_date`, `write_date`) junto con los campos propios del modelo (`name`, `cliente`, `equipo`, `numero_serie`, `estado`, `fecha_entrada`, `averia`, `en_garantia`, `presupuesto`).

### Ficha del modelo `parguela.reparacion` en Odoo

![Búsqueda del modelo parguela.reparacion en Ajustes Técnico](capturas/Captura%20desde%202026-12-17%2009-32-33.png)

![Campos y configuración del modelo parguela.reparacion](capturas/Captura%20desde%202026-12-17%2009-32-40.png)

Vista desde **Ajustes → Técnico → Estructura de la base de datos → Modelos** filtrando por `parguela.reparacion`. En la ficha del modelo se muestran los campos definidos, sus tipos y cuáles son requeridos (como `cliente` y `estado`), además de los permisos configurados en `security/ir.model.access.csv`.

## 3. Hito 3. Pantallas

### Menú de aplicación y vista de lista con las tres reparaciones

![Vista de lista con las reparaciones REP-001, REP-002 y REP-003](capturas/Captura%20desde%202026-12-17%2009-40-53.png)

Acceso desde **Taller → Gestión → Reparaciones** mostrando la vista de lista con las tres reparaciones creadas (`REP-001`, `REP-002` y `REP-003`). Se visualizan las columnas de referencia, cliente, equipo, fecha de entrada, estado y presupuesto.

### Formularios de las reparaciones (`REP-001`, `REP-002` y `REP-003`)

![Formulario de la reparación REP-001](capturas/Captura%20desde%202026-12-17%2009-39-39.png)

![Formulario de la reparación REP-002](capturas/Captura%20desde%202026-12-17%2009-39-10.png)

![Formulario de la reparación REP-003](capturas/Captura%20desde%202026-12-17%2009-40-45.png)

Vistas de formulario de los tres registros creados: `REP-001` (*Distribuciones Atlántico S.L.*, *Portátil Pro 14"*, serie `HW001-0002`, *En reparación*, `45,00 €`, en garantía), `REP-002` (*Ferretería O Castro*, *Router wifi 6 profesional*, sin número de serie, *Recibida*, `30,00 €`, sin garantía) y `REP-003` (*Distribuciones Atlántico S.L.*, *Portátil Pro 14"*, serie `HW001-0001`, *Entregada*, `0,00 €`, en garantía). Se aprecia la distribución en dos bloques (*Cliente y equipo* y *Taller*) y el campo de avería.

### Aviso al intentar guardar sin cliente (campo obligatorio)

![Aviso de campos obligatorios al guardar sin cliente](capturas/Captura%20desde%202026-12-17%2009-36-38.png)

Intento de guardar un nuevo registro dejando vacío el campo `cliente` (marcado como `required=True`). Odoo bloquea la operación y muestra el aviso **Faltan campos obligatorios** resaltando en rojo los campos requeridos sin rellenar.

## 4. Hito 4. Búsqueda y ciclo

### Filtro por `Pendientes` y búsqueda por número de serie

![Búsqueda por número de serie HW001](capturas/Captura%20desde%202026-12-17%2009-43-36.png)

![Lista filtrada por Pendientes](capturas/Captura%20desde%202026-12-17%2009-44-08.png)

Aplicación del filtro **Pendientes** (`[('estado', '!=', 'entregada')]`), que muestra las reparaciones no entregadas (`REP-002` y `REP-001`), y comprobación de la búsqueda por **Número de serie** (`HW001`), devolviendo las dos reparaciones coincidentes (`REP-001` y `REP-003`).

### Agrupación por `Estado`

![Lista agrupada por Estado](capturas/Captura%20desde%202026-12-17%2009-44-20.png)

Vista de lista combinando el filtro **Pendientes** con la agrupación **Estado** (`context="{'group_by': 'estado'}"`). Los registros quedan agrupados bajo sus respectivos estados (*Recibida* y *En reparación*) con sus subtotales de presupuesto.

### Tabla borrada en pgAdmin tras desinstalar y reinstalación del módulo

![Tablas en pgAdmin tras desinstalar el módulo](capturas/Captura%20desde%202026-12-17%2009-46-05.png)

![Módulo reinstalado con REP-001 creado](capturas/Captura%20desde%202026-12-17%2009-48-15.png)

Tras **Desinstalar** el módulo en Odoo y refrescar en pgAdmin, la tabla `parguela_reparacion` desaparece de la base de datos. Al volver a instalar con **Activar**, el esquema y el menú se recrean limpios y se crea de nuevo `REP-001` para dejar la base con registro.

## 5. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 2026-12-17 | `Permission denied` al editar ficheros o problemas con `git` tras ejecutar `scaffold` | Los ficheros generados dentro del contenedor quedaron con permisos/propietario de `root` o del usuario del contenedor | Se ejecutó `chmod -R 777` dentro del contenedor y `chown -R $USER:$USER` en el host, comprobando con `ls -l` |
| 2026-12-17 | El módulo no aparecía en **Aplicaciones** al buscar inicialmente | Faltaba actualizar la lista de aplicaciones con el filtro `Aplicaciones` quitado o asegurar la carga de la ruta/configuración | Se actualizó la lista de aplicaciones en modo desarrollador, se retiró el filtro `Aplicaciones` y se verificó `addons_path` en `odoo.conf` |
| 2026-12-17 | Intentar guardar un registro sin `cliente` bloqueaba el guardado | El campo `cliente` está definido con `required=True` en el modelo `parguela.reparacion` | Se rellenó el campo `cliente` (y demás campos requeridos) antes de guardar cada reparación |
| 2026-12-17 | Carpetas `__pycache__` aparecían en el repositorio remoto | Git rastreaba los ficheros compilados de Python antes de añadir la regla de exclusión | Se configuró `.gitignore` y se eliminaron del índice con `git rm -r --cached` antes del *push* |

## 6. Declaración de uso de IA

* **Herramienta utilizada:** Asistente de IA conversacional (Gemini).
* **Para qué se usó:** Ayuda para revisar la configuración del entorno Docker/Odoo 19, verificar la estructura del módulo (`models`, `security`, `views`), redactar este `README.md` a partir de las capturas y el enunciado de la *Tarea 15*, y organizar los pasos de comprobación y *commits*.
* **Qué se cambió de su salida:** Se adaptaron las rutas, nombres de contenedor (`sxe-odoo-1`), usuario (`dam26`), capturas reales de `SXE_15.zip` y el registro de incidencias a lo ejecutado en la máquina de desarrollo.
* **Problemas del Proyecto:** Despues de hacer el proyecto creo que ha estado bien comparado con el 11-13, son cosas más rapidas asi que si solo tardas 1 hora y no 3-4 ayuda bastante. Aparte de esto utilice la IA para entender ciertas cosas concretas como algun paso que me pedia reiniciar algo en especifico o que al inicio no me salia el modulo de parguela porque no habia guardado, por el resto creo que esta y la 14 me han sido mucho más faciles que las anteriores. A por cierto se que a la hora de hacer las 3 reparaciones el "-" esta separado eso fue sin querer a la hora de pegar todo, esta arreglado asi que no me mates. 
