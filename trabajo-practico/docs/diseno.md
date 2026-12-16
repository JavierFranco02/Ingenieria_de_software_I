---
title: "Diseño"
layout: default
---
 
[← Volver al inicio](../../index.md)
 
# Entrega 3 · Diseño

> *Cómo se construirá el sistema: arquitectura y detalle técnico.*

---

## 1. Arquitectura del sistema

**Estilo arquitectónico elegido:** Arquitectura en capas (presentación, negocio y acceso a datos) dentro de un esquema cliente-servidor, donde el navegador y el servidor se comunican mediante una API REST.

**Diagrama de arquitectura:**

![Diagrama de arquitectura de ChipeSoft](../diagramas/arquitectura.png)

Para entender cómo se reparte el trabajo dentro del sistema, esta es la función de cada capa:

| Capa | Qué contiene | Qué hace |
|---|---|---|
| Cliente (navegador) | Vistas HTML5 + CSS (Bootstrap 5) y lógica de interfaz en JavaScript | Muestra las pantallas, valida lo básico (campos vacíos, números) y llama a la API con `fetch`. No contiene reglas de negocio. |
| Presentación (API REST) | Controladores `@RestController`, DTO y configuración de seguridad | Recibe las peticiones HTTP, verifica la sesión y el rol, convierte JSON a DTO y responde con el código HTTP que corresponde. |
| Negocio | Servicios `@Service` | Aplica las reglas de negocio (RN-01 a RN-13), coordina varias entidades y define las transacciones. |
| Acceso a datos | Repositorios Spring Data JPA | Guarda y consulta las entidades en PostgreSQL. No contiene lógica de negocio. |
| Modelo de dominio | Entidades JPA | Representan los datos del negocio y los cálculos que dependen de un solo objeto (subtotal, monto a rendir, efectivo esperado). Las usan las tres capas del servidor. |

**Estructura de paquetes del backend** (carpeta `src/`):

```
src/main/java/py/chipesoft/
├─ controlador/   → controladores REST
├─ dto/           → objetos de entrada y salida de la API
├─ servicio/      → servicios de negocio y estrategias de pago
├─ repositorio/   → interfaces Spring Data JPA
├─ modelo/        → entidades y enumeraciones
├─ seguridad/     → configuración de Spring Security
└─ excepcion/     → ReglaNegocioException y manejador global de errores
src/main/resources/
├─ static/        → frontend (HTML, CSS, JS)
└─ db/migration/  → scripts Flyway del esquema
```

**Decisiones de seguridad:** para que cada empleado vea solo lo que le corresponde, el acceso se controla con sesión HTTP (cookie `HttpOnly`) y Spring Security. Cada ruta de la API exige el rol que corresponde (RF-01), las contraseñas se guardan con BCrypt (RNF-03) y las peticiones que cambian datos llevan protección CSRF.

**Justificación:**

ChipeSoft va a funcionar en un solo local, con tres personas usándolo a la vez como máximo: quien atiende el mostrador, el maestro chipero en la cocina y la dueña cuando quiere revisar sus ingresos. No necesita repartirse entre varios servidores ni atender a miles de clientes. Lo que sí necesita es cuidar muy bien el dinero y el stock, porque los descuadres de caja y el desorden en las existencias son justamente los problemas que dieron origen al proyecto. Por eso se buscó un estilo que fuera sencillo de construir y de mantener para un equipo de cinco estudiantes, pero que no deje que una pantalla se salte las reglas del negocio. La arquitectura en capas sobre un esquema cliente-servidor cumple con las dos cosas, y se eligió por los siguientes motivos:

1. **Protege las reglas del negocio.** Al reunirlas todas en la capa de negocio, ninguna pantalla puede saltárselas: no hay forma de vender con la caja cerrada ni de dejar el stock en negativo, sin importar desde dónde se pida la operación. Es el mismo papel que hoy cumple `reglas.js` en el prototipo, que en el sistema real pasa a ser la capa de servicios.
2. **Cuida el dinero y el stock.** Una venta, el descuento de las chipas y el ingreso a la caja se guardan juntos o no se guardan (RNF-08). Así se evita el caso que más preocupa al negocio: una venta anotada cuyo stock no bajó, o al revés.
3. **Reduce el riesgo técnico más importante del proyecto.** En la Conceptualización se identificó la dificultad de integrar el Frontend (JavaScript) con el Backend (Java). Con la API REST como único punto de contacto entre ambos, cada integrante puede avanzar en su parte sin esperar a los demás, y el acuerdo entre las dos queda escrito en la sección 2.2.
4. **Permite que todos los equipos vean la misma información.** El prototipo guarda sus datos en el navegador de una sola PC, pero en la chipería real lo que registra el cajero tiene que reflejarse en la pantalla del maestro chipero. Por eso los datos viven en un servidor con una base de datos común, y los equipos del local son solo clientes que se conectan a él.
5. **Es fácil de instalar y de operar.** Al servir el frontend desde la misma aplicación, todo el sistema se entrega como un único archivo `.jar` y no hay que configurar nada extra para que las pantallas hablen con el servidor. Eso importa en un negocio familiar que no cuenta con una persona dedicada a sistemas.
6. **Es la opción más realista para este equipo y este plazo.** Java y Spring Boot son las tecnologías que el grupo ya conoce (viabilidad técnica de la Conceptualización). Un diseño en microservicios, en cambio, agregaría mucha complejidad sin ningún beneficio para un negocio con 3 usuarios simultáneos (RNF-01).

Los requisitos no funcionales del Análisis también se tradujeron en decisiones concretas de diseño:

| Requisito | Decisión de diseño |
|---|---|
| RNF-01 Rendimiento de la venta | Una sola petición `POST /api/ventas` hace todo el registro; índices en las claves foráneas y consultas por clave primaria. |
| RNF-02 Reportes | Los totales se calculan en la base con `SUM` y `GROUP BY` sobre `venta(fecha_hora)` indexada, no en memoria. |
| RNF-03 Contraseñas | Hash BCrypt en la columna `password_hash`. |
| RNF-04 Trazabilidad | Cada operación guarda usuario y fecha/hora: `caja`, `horneada`, `salida_canastero` y `pedido` tienen `usuario_id`; la venta y el arqueo quedan ligados al usuario por su caja. |
| RNF-05 y RNF-06 Usabilidad | Pantallas del prototipo: venta en 2 clics desde el inicio, botones grandes y mensajes de error claros. |
| RNF-07 Disponibilidad | La aplicación y PostgreSQL corren como servicios del sistema operativo con reinicio automático. |
| RNF-08 Integridad | `@Transactional` en los servicios que guardan datos (venta, caja, canasteros, horneada y pedido), más restricciones `CHECK` en la base. |
| RNF-09 Costo cero | Todo el stack es de código abierto (sección 9). |

---

## 2. Diagrama de clases de diseño

### 2.1 Clases del modelo (entidades)

![Diagrama de clases de diseño: modelo](../diagramas/clases-diseno.png)

Este diagrama parte del modelo de dominio de la fase de Análisis y le suma lo que hace falta para programarlo: tipos de datos, visibilidad, métodos y composiciones. En palabras simples, así es como el negocio de la chipería queda representado dentro del sistema:

- **`Usuario`** es cada persona que entra al sistema. Su rol decide qué pantallas puede ver: el cajero no entra a los reportes y la dueña no registra ventas. Es quien abre las cajas y registra horneadas, salidas de canasteros y pedidos.
- **`Caja`** es el turno de trabajo del cajero, desde que lo abre con un monto inicial hasta que lo cierra. Sabe calcular cuánto efectivo debería haber en el cajón (`efectivoEsperado(ventasEfectivo, rendiciones)`, RN-09): lo que había al empezar, más las ventas en efectivo, más lo que rindieron los canasteros. Al cerrarse deja un `ArqueoCaja` con lo que se contó y la diferencia.
- **`Venta` y `DetalleVenta`** son cada compra del mostrador y sus líneas (por ejemplo, 3 chipas almidón y 2 mbejú). Forman una composición: una línea no existe sin su venta. Cada línea guarda el precio del momento, de modo que si más adelante cambia el precio de un producto, las ventas anteriores no se alteran.
- **`Producto`** es cada tipo de chipa, con su precio y su stock. Es el que se encarga de que el stock nunca quede en negativo (RN-02), mediante `descontarStock` y `aumentarStock`.
- **`Horneada`** es cada tanda que sale del horno: qué producto, cuántas unidades y quién la registró.
- **`SalidaCanastero` y `DetalleSalida`** guardan lo que se lleva cada canastero por la mañana y lo que devuelve por la tarde. La salida sabe calcular cuánto dinero debe entregar el canastero (`calcularMontoARendir()`, RN-07) y se vincula a la caja que recibe ese dinero cuando rinde (RN-13).
- **`Pedido` y `DetallePedido`** son las reservas para eventos con su seña; `saldoPendiente()` indica cuánto falta cobrar.

Los montos de dinero se manejan como `long` porque el guaraní no usa decimales.

Las enumeraciones (`Rol`, `EstadoCaja`, `FormaPago`, `EstadoSalida` y `EstadoPedido`) aparecen en el diagrama con el estereotipo «enumeration». En `Rol`, `PRODUCCION` corresponde al Maestro Chipero.

### 2.2 Clases de control, servicio y acceso a datos

**Controladores, servicios y estrategias de pago:**

![Diagrama de clases de diseño: controladores y servicios](../diagramas/clases-servicios.png)

**Repositorios (acceso a datos):**

![Diagrama de clases de diseño: repositorios](../diagramas/clases-repositorios.png)

Cada repositorio extiende `JpaRepository`, de donde hereda `findById`, `findAll` y `save`, y agrega solo las consultas propias que necesita. El parámetro `u: Usuario` de controladores y servicios es el usuario autenticado, que entrega Spring Security y permite registrar quién hizo cada operación (RNF-04).

Detrás de cada pantalla hay tres piezas que se reparten el trabajo: un controlador que recibe lo que el usuario hizo, un servicio que decide si eso se puede hacer y un repositorio que lo guarda. Los servicios no trabajan del todo solos: `StockService` (el caso de uso incluido CU-10) lo usan la venta, la horneada y la salida y rendición de canasteros, porque todas mueven el stock; y `CajaService` lo usan la venta y la rendición, porque ambas necesitan que haya una caja abierta.

La forma de pago se resuelve con una estrategia (`PagoStrategy`), porque cobrar en efectivo y cobrar con tarjeta o transferencia no se valida igual: `PagoEfectivo` comprueba que el monto recibido cubra el total y calcula el vuelto (RN-03), mientras que `PagoElectronico` exige anotar el número de comprobante y no calcula vuelto (CU-11).

La siguiente tabla es el acuerdo entre el Frontend y el Backend: qué se le puede pedir al servidor y quién puede hacerlo.

**Endpoints principales de la API REST:**

| Método y ruta | Rol que puede usarlo | Caso de uso |
|---|---|---|
| `POST /api/auth/login` · `POST /api/auth/logout` | Todos | CU-01 |
| `POST /api/cajas/abrir` | Cajero | CU-02 |
| `GET /api/cajas/actual` | Cajero | CU-04 (estado de la caja y efectivo esperado) |
| `POST /api/cajas/cerrar` | Cajero | CU-04 |
| `GET /api/productos` · `GET /api/productos/poco-stock` | Cajero, Maestro Chipero | CU-03, CU-05 |
| `POST /api/ventas` · `GET /api/ventas/ultimas` | Cajero | CU-03, CU-11 |
| `POST /api/horneadas` · `GET /api/horneadas/hoy` | Maestro Chipero | CU-05 |
| `GET /api/canasteros` | Cajero | CU-06, CU-07 |
| `POST /api/canasteros/{id}/salidas` | Cajero | CU-06 |
| `POST /api/canasteros/salidas/{id}/rendicion` | Cajero | CU-07 |
| `POST /api/pedidos` · `GET /api/pedidos` | Cajero | CU-08 |
| `GET /api/reportes/ingresos?modo=dia\|semana` · `/ranking` · `/origen` | Dueño | CU-09 |

Cuando algo no se puede hacer, el servidor lo dice con claridad: si se rompe una regla del negocio responde `409 Conflict` con un mensaje en español listo para mostrarse al empleado; si los datos vienen mal formados, `400 Bad Request`; si falta iniciar sesión, `401`; y si el rol no tiene permiso, `403`.

---

## 3. Diseño de base de datos

**Modelo entidad-relación / diagrama físico:**

![Modelo entidad-relación de ChipeSoft](../diagramas/modelo-er.png)

*Notación: pata de gallo. Una barra indica «uno», la pata indica «muchos» y el círculo indica «opcional».*

**Diccionario de datos (tablas principales):**

Convenciones: los montos de dinero son `BIGINT` en guaraníes; las fechas con hora son `TIMESTAMP`; las enumeraciones se guardan como `VARCHAR` con una restricción `CHECK`; todas las claves primarias son autonuméricas (`GENERATED ALWAYS AS IDENTITY`).

### Tabla: usuario

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del usuario. |
| nombre | VARCHAR(100) | NOT NULL | Nombre que se muestra en el sistema. |
| username | VARCHAR(50) | NOT NULL, UNIQUE | Nombre de usuario para iniciar sesión. |
| password_hash | VARCHAR(100) | NOT NULL | Contraseña con hash BCrypt (RNF-03). |
| rol | VARCHAR(20) | NOT NULL, CHECK en (`CAJERO`, `PRODUCCION`, `DUENO`) | Rol que define los permisos (RF-01). |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Permite dar de baja a un usuario sin borrar su historial. |

### Tabla: producto

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del producto. |
| nombre | VARCHAR(60) | NOT NULL, UNIQUE | Nombre del producto (chipa almidón, mbejú, etc.). |
| precio | BIGINT | NOT NULL, CHECK precio > 0 | Precio unitario actual en Gs. |
| stock | INTEGER | NOT NULL, DEFAULT 0, CHECK stock >= 0 | Unidades disponibles en el mostrador (RN-02). |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica si el producto se ofrece actualmente. |

### Tabla: caja

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del turno de caja. |
| usuario_id | BIGINT | NOT NULL, FK → usuario | Cajero que abrió la caja. |
| fecha_apertura | TIMESTAMP | NOT NULL | Fecha y hora de apertura (RNF-04). |
| fecha_cierre | TIMESTAMP | NULL | Fecha y hora de cierre; nula mientras está abierta. |
| monto_inicial | BIGINT | NOT NULL, CHECK monto_inicial >= 0 | Efectivo con el que arranca el turno. |
| estado | VARCHAR(10) | NOT NULL, CHECK en (`ABIERTA`, `CERRADA`) | Estado de la caja. |

Índice único parcial sobre `usuario_id` donde `estado = 'ABIERTA'`: garantiza que un Cajero no tenga dos cajas abiertas (RN-04).

### Tabla: arqueo_caja

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del arqueo. |
| caja_id | BIGINT | NOT NULL, UNIQUE, FK → caja | Caja que se cerró con este arqueo (una caja tiene un solo arqueo). |
| fecha | TIMESTAMP | NOT NULL | Fecha y hora del arqueo. |
| efectivo_esperado | BIGINT | NOT NULL | Efectivo que debía haber según el sistema (RN-09). |
| efectivo_contado | BIGINT | NOT NULL | Efectivo que el Cajero contó. |
| diferencia | BIGINT | NOT NULL | Contado menos esperado. |
| observacion | VARCHAR(255) | NULL, CHECK (diferencia = 0 OR observacion IS NOT NULL) | Explicación obligatoria si hay diferencia (RN-09). |

### Tabla: venta

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Número de venta. |
| caja_id | BIGINT | NOT NULL, FK → caja | Caja abierta en la que se registró (RN-01). |
| fecha_hora | TIMESTAMP | NOT NULL | Momento de la venta (RNF-04). |
| total | BIGINT | NOT NULL, CHECK total > 0 | Total de la venta en Gs. |
| forma_pago | VARCHAR(15) | NOT NULL, CHECK en (`EFECTIVO`, `TARJETA`, `TRANSFERENCIA`) | Forma de pago. |
| monto_recibido | BIGINT | NULL, CHECK (forma_pago <> 'EFECTIVO' OR monto_recibido >= total) | Dinero entregado por el cliente; solo en efectivo (RN-03). |
| vuelto | BIGINT | NULL | Vuelto entregado; solo en efectivo. |
| referencia_pago | VARCHAR(50) | NULL | Número de comprobante en pagos con tarjeta o transferencia (CU-11). |

### Tabla: detalle_venta

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador de la línea. |
| venta_id | BIGINT | NOT NULL, FK → venta | Venta a la que pertenece. |
| producto_id | BIGINT | NOT NULL, FK → producto | Producto vendido. |
| cantidad | INTEGER | NOT NULL, CHECK cantidad > 0 | Unidades vendidas. |
| precio_unitario | BIGINT | NOT NULL | Precio del producto en el momento de la venta. |
| subtotal | BIGINT | NOT NULL | Cantidad por precio unitario. |

### Tabla: horneada

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador de la horneada. |
| producto_id | BIGINT | NOT NULL, FK → producto | Producto que salió del horno. |
| usuario_id | BIGINT | NOT NULL, FK → usuario | Maestro Chipero que la registró (RNF-04). |
| cantidad | INTEGER | NOT NULL, CHECK cantidad > 0 | Unidades producidas (RN-10). |
| fecha_hora | TIMESTAMP | NOT NULL | Momento del registro. |

### Tabla: canastero

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del canastero. |
| nombre | VARCHAR(100) | NOT NULL | Nombre del vendedor ambulante. |
| telefono | VARCHAR(30) | NULL | Teléfono de contacto. |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica si sigue trabajando con la chipería. |

### Tabla: salida_canastero

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador de la salida. |
| canastero_id | BIGINT | NOT NULL, FK → canastero | Canastero que se llevó los productos. |
| usuario_id | BIGINT | NOT NULL, FK → usuario | Cajero que registró la salida (RNF-04). |
| caja_id | BIGINT | NULL, FK → caja | Caja que recibió el dinero; se completa al rendir (RN-13). |
| fecha_salida | TIMESTAMP | NOT NULL | Momento en que salió con los productos. |
| estado | VARCHAR(10) | NOT NULL, CHECK en (`PENDIENTE`, `LIQUIDADA`) | Estado de la salida. |
| fecha_rendicion | TIMESTAMP | NULL | Momento de la rendición. |
| monto_a_rendir | BIGINT | NULL | Dinero que debía entregar (RN-07). |
| monto_recibido | BIGINT | NULL | Dinero que efectivamente entregó. |
| diferencia | BIGINT | NULL | Recibido menos monto a rendir. |
| observacion | VARCHAR(255) | NULL | Explicación de la diferencia, si existe. |

Índice único parcial sobre `canastero_id` donde `estado = 'PENDIENTE'`: un canastero no puede tener dos salidas sin rendir (RN-12).

### Tabla: detalle_salida

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador de la línea. |
| salida_id | BIGINT | NOT NULL, FK → salida_canastero | Salida a la que pertenece. |
| producto_id | BIGINT | NOT NULL, FK → producto | Producto entregado. |
| cantidad_entregada | INTEGER | NOT NULL, CHECK cantidad_entregada > 0 | Unidades que se llevó. |
| cantidad_devuelta | INTEGER | NOT NULL, DEFAULT 0, CHECK (cantidad_devuelta >= 0 AND cantidad_devuelta <= cantidad_entregada) | Unidades que devolvió (RN-08). |

### Tabla: pedido

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador del pedido. |
| usuario_id | BIGINT | NOT NULL, FK → usuario | Cajero que lo registró (RNF-04). |
| cliente | VARCHAR(100) | NOT NULL | Nombre del cliente. |
| telefono | VARCHAR(30) | NULL | Teléfono de contacto. |
| fecha_registro | DATE | NOT NULL | Fecha en que se tomó el pedido. |
| fecha_entrega | DATE | NOT NULL, CHECK fecha_entrega >= fecha_registro | Fecha de entrega acordada (RN-06). |
| total | BIGINT | NOT NULL, CHECK total > 0 | Total del pedido. |
| sena | BIGINT | NOT NULL, CHECK (sena > 0 AND sena <= total) | Pago anticipado (RN-05). |
| estado | VARCHAR(15) | NOT NULL, CHECK en (`CONFIRMADO`) | Estado del pedido. |

### Tabla: detalle_pedido

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BIGINT | PK | Identificador de la línea. |
| pedido_id | BIGINT | NOT NULL, FK → pedido | Pedido al que pertenece. |
| producto_id | BIGINT | NOT NULL, FK → producto | Producto solicitado. |
| cantidad | INTEGER | NOT NULL, CHECK cantidad > 0 | Unidades pedidas. |
| precio_unitario | BIGINT | NOT NULL | Precio acordado al registrar el pedido. |

**Índices adicionales** (además de las claves primarias y los únicos indicados): `venta(caja_id)`, `venta(fecha_hora)`, `detalle_venta(venta_id)`, `horneada(fecha_hora)`, `salida_canastero(canastero_id, estado)` y `pedido(fecha_entrega)`. Cubren las consultas del Punto de Venta, del cierre de caja y de los reportes (RNF-01 y RNF-02).

Los nombres de tablas y campos usan los mismos términos del glosario de la [Conceptualización](conceptualizacion.md) y del modelo de dominio del [Análisis](analisis.md): horneada, canastero, salida, arqueo de caja, seña y pedido.

**Nivel de normalización alcanzado:** 3FN. Cada tabla tiene una clave primaria simple y todos sus campos dependen solo de ella: las líneas de venta, salida y pedido están en tablas aparte (1FN), no hay claves compuestas con dependencias parciales (2FN) y los datos de otras entidades se referencian por clave foránea en vez de copiarse (3FN). Por ejemplo, el cajero de una venta no se repite en `venta` porque se obtiene a través de su caja. El saldo pendiente de un pedido no se guarda porque se calcula como `total − sena`.

Hay una excepción deliberada: `precio_unitario`, `subtotal`, `total`, `vuelto`, `monto_a_rendir` y `diferencia` se guardan aunque podrían calcularse. Son valores históricos: si mañana cambia el precio de un producto, las ventas y rendiciones ya cerradas deben conservar lo que realmente se cobró. Se controlan con restricciones `CHECK` y con la lógica de los servicios.

El esquema se crea y versiona con scripts Flyway (`db/migration`), de modo que todos los integrantes trabajan con la misma estructura.

---

## 4. Diagramas de secuencia de diseño

Se diagraman los cinco casos de uso principales especificados en la sección 3 del [Análisis](analisis.md): CU-03, CU-04, CU-05, CU-07 y CU-08. Incluyen además CU-10 (actualizar stock, mediante `StockService`) y CU-11 (pago electrónico, mediante `PagoStrategy`). Todos recorren las capas interfaz → controlador → servicio → repositorio, los mensajes entre clases son métodos de los diagramas de la sección 2 y cada uno muestra su flujo de error.

### 4.1 CU-03 · Registrar venta

![Diagrama de secuencia de diseño: registrar venta](../diagramas/secuencia-diseno-registrar-venta.png)

Cuando el Cajero toca «Confirmar venta», el Frontend envía los datos al servidor (`POST /api/ventas`): qué productos y cuántos, la forma de pago y, según el caso, el monto recibido o el número de comprobante. `VentaController` recibe el pedido y se lo pasa a `VentaService`, que lo atiende dentro de una única transacción, paso a paso:

1. Primero comprueba que haya una caja abierta, preguntándole a `CajaService`. Si no la hay, la venta no sigue (RN-01).
2. Luego recorre cada línea: busca el producto, le pide a `StockService` que descuente las unidades y agrega la línea a la venta. Si las unidades no alcanzan, se frena (RN-02).
3. Cuando están todas las líneas, la venta calcula su total.
4. Después consulta a la estrategia de pago. En efectivo, revisa que el monto recibido alcance y calcula el vuelto (RN-03); con tarjeta o transferencia, exige el número de comprobante y no hay vuelto (CU-11).
5. Por último, registra el pago y guarda la venta con todas sus líneas.

Si algo falla en cualquier punto, se deshace todo lo hecho hasta ese momento, de modo que el stock vuelve a quedar como estaba, y el Cajero recibe un mensaje claro (`409 Conflict`). Si todo sale bien, recibe el comprobante interno (`201 Created`). Así nunca queda una venta a medias (RNF-08).

### 4.2 CU-04 · Arquear y cerrar caja

![Diagrama de secuencia de diseño: arqueo y cierre de caja](../diagramas/secuencia-diseno-cierre-caja.png)

Cuando el Cajero toca «Cerrar caja», el Frontend le pide al servidor los datos del arqueo (`GET /api/cajas/actual`). `CajaController` se lo pasa a `CajaService`, y el cierre se resuelve en dos momentos: primero se muestra cuánto efectivo debería haber y después se confirma.

1. `CajaService` busca la caja abierta del Cajero.
2. Suma las ventas cobradas en efectivo en esa caja y las rendiciones de canasteros que entraron en ella.
3. La caja calcula el efectivo esperado: monto inicial más ventas en efectivo más rendiciones (RN-09), y el Cajero lo ve en pantalla.
4. El Cajero cuenta el dinero, ingresa el efectivo contado y confirma (`POST /api/cajas/cerrar`). El servidor vuelve a calcular el efectivo esperado, sin confiar en el valor que tenía la pantalla.
5. Con esos datos crea el arqueo, que calcula la diferencia y revisa si hace falta una observación.
6. Si todo está en orden, la caja se marca como cerrada y se guardan el arqueo y la caja. Desde ese momento ya no admite movimientos (RN-11).

Si hay diferencia y falta la observación, no se guarda nada, la caja sigue abierta y el Cajero recibe un mensaje claro (`409 Conflict`). Si el cierre se completa, ve el resumen del día (`200 OK`). Si cancela antes de confirmar, no se envía ninguna petición.

### 4.3 CU-05 · Registrar horneada

![Diagrama de secuencia de diseño: registrar horneada](../diagramas/secuencia-diseno-horneada.png)

Cuando el Maestro Chipero elige el producto, ingresa la cantidad y confirma, el Frontend envía los datos al servidor (`POST /api/horneadas`). `HorneadaController` los pasa a `HorneadaService`, que los atiende dentro de una única transacción:

1. Primero revisa que la cantidad sea un número entero mayor a 0 (RN-10).
2. Busca el producto que se horneó.
3. Le pide a `StockService` que sume las unidades, y el producto aumenta su stock (CU-10).
4. Crea la horneada con el producto, la cantidad y el usuario, con su fecha y hora (RNF-04).
5. Por último, guarda la horneada.

Si la cantidad no es válida, no se guarda nada y el Maestro Chipero recibe un mensaje claro (`409 Conflict`). Si todo sale bien, ve el stock actualizado (`201 Created`).

### 4.4 CU-07 · Registrar devolución y rendición

![Diagrama de secuencia de diseño: devolución y rendición de un canastero](../diagramas/secuencia-diseno-rendicion.png)

Al volver el canastero por la tarde, el Cajero ingresa lo que devolvió y el dinero que entregó, y el Frontend lo envía al servidor (`POST /api/canasteros/salidas/{id}/rendicion`). `CanasteroController` lo pasa a `CanasteroService`, que lo atiende también dentro de una única transacción:

1. Primero obtiene la caja abierta, porque el dinero tiene que entrar a algún lado (RN-13), y la salida pendiente de ese canastero.
2. Le pide a la propia salida que registre lo devuelto. Si el canastero devolvió más de lo que se llevó, se rechaza (RN-08).
3. La salida calcula cuánto debía rendir, de acuerdo con lo que entregó y lo que devolvió (RN-07).
4. Por cada producto devuelto, `StockService` suma las unidades otra vez al stock del mostrador.
5. La salida se da por liquidada con el dinero recibido y queda asociada a la caja; si hay diferencia, se exige escribir una observación.
6. Se guarda la salida, con lo que el dinero recibido pasa a formar parte del efectivo esperado en el arqueo (RN-09).

Igual que en la venta, si alguna regla no se cumple se deshace todo y el Cajero recibe un mensaje claro (`409 Conflict`). Si todo sale bien, ve el resultado de la rendición (`200 OK`).

### 4.5 CU-08 · Registrar pedido con seña

![Diagrama de secuencia de diseño: registrar pedido con seña](../diagramas/secuencia-diseno-pedido.png)

Cuando el Cajero carga los datos del cliente, los productos, la fecha de entrega y la seña, y confirma el pedido, el Frontend los envía al servidor (`POST /api/pedidos`). `PedidoController` se lo pasa a `PedidoService`, que lo atiende dentro de una única transacción:

1. Recorre cada producto pedido: lo busca y lo agrega como una línea del pedido, con su precio actual.
2. El pedido calcula su total.
3. Después valida que la seña sea mayor a 0 y no supere el total (RN-05), y que la fecha de entrega no sea anterior a la fecha actual (RN-06).
4. Si ambas reglas se cumplen, guarda el pedido con todas sus líneas.
5. Por último, calcula el saldo pendiente.

Si la seña o la fecha no son válidas, no se guarda nada y el Cajero recibe un mensaje claro (`409 Conflict`). Si todo sale bien, ve el saldo pendiente y el pedido aparece en la agenda (`201 Created`).

---

## 5. Diseño de interfaz de usuario

**Prototipo navegable:** [Abrir el prototipo interactivo](../prototipo-interfaz-interactiva/login.html). Cuentas de prueba: `cajero` / `caja123`, `maestro` / `horno123` y `dueno` / `dueno123`.

El prototipo es de alta fidelidad: ya tiene el aspecto final, funciona con datos de prueba y aplica las mismas reglas de negocio que tendrá el sistema real. Por eso casi todo se aprovecha en la implementación: `reglas.js` pasa a ser la capa de servicios en Java, `datos.js` (que guarda en el navegador) pasa a ser PostgreSQL, `sesion.js` pasa a ser Spring Security, y las pantallas HTML, CSS y JS se conservan y se conectan a la API REST.

La interfaz se pensó para quienes la van a usar todos los días, en pleno movimiento del mostrador y sin mucha experiencia con computadoras. Estos son los criterios que guiaron el diseño:

| Aspecto | Decisión |
|---|---|
| Identidad visual | Azul oscuro (`#1c2a5e`) como color principal y dorado (`#f2b632`) como acento, que remite al color de la chipa. Verde y rojo se reservan para estados (caja abierta/cerrada, diferencia a favor/en contra, poco stock). |
| Tipografía | Bricolage Grotesque para títulos y Figtree para el texto, con alternativas del sistema si no cargan. |
| Estructura | Menú lateral con las pantallas que corresponden al rol del usuario, barra superior con el estado de la caja (solo Cajero) y el botón de modo claro/oscuro, y contenido en tarjetas. |
| Navegación por rol | El Cajero ve Inicio, Punto de Venta, Canasteros, Pedidos y Cierre de caja; el Maestro Chipero, Inicio y Horneada; el Dueño, Inicio y Reportes. Una pantalla sin permiso muestra un aviso y no su contenido. |
| Confirmaciones y errores | Las acciones delicadas (abrir caja, cerrar caja, registrar salida o rendición) usan ventanas de diálogo; los errores y los éxitos se muestran en avisos breves en un idioma claro, no como códigos. |
| Usabilidad (RNF-05, RNF-06) | Productos como botones grandes tocables, vuelto calculado al instante y accesos directos desde el inicio. |
| Accesibilidad | Etiquetas en todos los campos, foco visible al navegar con teclado, botones con texto alternativo y animaciones que respetan la preferencia de movimiento reducido del usuario. |
| Adaptable | Las pantallas se reacomodan en una columna en pantallas angostas (tablet o celular). |
| Modo oscuro | Se activa a mano o según la preferencia del sistema, y se recuerda entre visitas. |

Las pantallas siguen el prototipo de la sección 6 del [Análisis](analisis.md) y los flujos de los casos de uso de su sección 3.

**Pantalla Iniciar sesión — alta fidelidad:**

![Pantalla de inicio de sesión](../diagramas/mockup-login.png)

**Pantalla Inicio (Cajero) — alta fidelidad:**

![Pantalla de inicio del Cajero](../diagramas/mockup-inicio-cajero.png)

**Pantalla Inicio (Maestro Chipero) — alta fidelidad:**

![Pantalla de inicio del Maestro Chipero](../diagramas/mockup-inicio-chipero.png)

**Pantalla Inicio (Dueño) — alta fidelidad:**

![Pantalla de inicio del Dueño](../diagramas/mockup-inicio-dueno.png)

**Pantalla Punto de Venta — alta fidelidad:**

![Pantalla del Punto de Venta](../diagramas/mockup-pos.png)

**Pantalla Canasteros — alta fidelidad:**

![Pantalla de Canasteros](../diagramas/mockup-canasteros.png)

**Diálogo de devolución y rendición — alta fidelidad:**

![Diálogo de devolución y rendición](../diagramas/mockup-dialogo-salida.png)

**Pantalla Pedidos — alta fidelidad:**

![Pantalla de Pedidos](../diagramas/mockup-pedidos.png)

**Pantalla Cierre de caja — alta fidelidad:**

![Pantalla de Cierre de caja](../diagramas/mockup-cierre-caja.png)

**Pantalla Horneada — alta fidelidad:**

![Pantalla de Horneada](../diagramas/mockup-horneada.png)

**Pantalla Reportes — alta fidelidad:**

![Pantalla de Reportes](../diagramas/mockup-reportes.png)

**Pantallas, casos de uso, datos y acciones:**

| Pantalla (archivo) | Caso de uso · rol | Campos y datos del modelo de dominio | Acciones | Navegación |
|---|---|---|---|---|
| Iniciar sesión (`login.html`) | CU-01 · todos | Usuario: nombre de usuario y contraseña | Ingresar | Lleva a Inicio según el rol |
| Inicio (`inicio.html`) | Apoyo a CU-01 · todos | Caja: estado y monto inicial; Venta: total del día; Horneada; Producto: stock; Pedido | Abrir caja, accesos directos | A POS, Canasteros, Pedidos, Horneada o Reportes según el rol |
| Punto de Venta (`pos.html`) | CU-03, CU-11 · Cajero | Producto: nombre, precio, stock; Venta: total, forma de pago, monto recibido, vuelto, referencia; Detalle de Venta: cantidad, subtotal | Buscar, agregar, cambiar cantidad, quitar, confirmar, cancelar | Menú lateral; comprobante al confirmar |
| Canasteros (`canasteros.html`) | CU-06, CU-07 · Cajero | Canastero: nombre; Salida: estado, monto a rendir, monto recibido, diferencia, observación; Detalle de Salida: cantidad entregada y devuelta | Registrar salida, registrar devolución y rendición | Diálogos sobre la misma pantalla |
| Pedidos (`pedidos.html`) | CU-08 · Cajero | Pedido: cliente, teléfono, fecha de entrega, total, seña, saldo; Detalle de Pedido: producto y cantidad | Agregar producto, quitar, confirmar pedido | Menú lateral; el pedido aparece en la agenda |
| Cierre de caja (`cierre.html`) | CU-04 · Cajero | Caja: monto inicial; Arqueo de Caja: efectivo esperado, contado, diferencia, observación; Venta: forma de pago | Confirmar cierre, cancelar | Desde el menú o «Cerrar caja»; cancelar vuelve al POS |
| Horneada (`horneada.html`) | CU-05 · Maestro Chipero | Horneada: cantidad, fecha y hora, usuario; Producto: nombre y stock | Registrar horneada | Menú lateral |
| Reportes (`reportes.html`) | CU-09 · Dueño | Venta: total, fecha, forma de pago; Salida: monto recibido; Producto: unidades vendidas | Alternar vista por día o semana | Desde Inicio o el menú |

La apertura de caja (CU-02) pide el monto inicial en un diálogo que se abre desde la barra superior o desde las pantallas que necesitan una caja abierta.

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Problema concreto que resuelve en ChipeSoft |
|---|---|---|
| MVC (Modelo-Vista-Controlador) | Modelo: entidades de `modelo`; Controlador: `VentaController`, `CajaController` y demás controladores; Vista: pantallas HTML y JS del navegador | En el prototipo, las pantallas y los datos viven en el mismo navegador, así que la cocina no ve lo que vende el mostrador. Al separar la vista del modelo, varias pantallas (POS, Horneada, Reportes) muestran el mismo stock y cambiar una no obliga a tocar el cálculo de la caja. |
| Service Layer (capa de servicios) | `VentaService`, `CajaService`, `CanasteroService` y demás servicios | Las reglas escritas en JavaScript (`reglas.js`) se pueden saltar desde el navegador. En los servicios del servidor no se puede vender con la caja cerrada (RN-01) ni dejar stock negativo (RN-02), y una venta se guarda completa o no se guarda (RNF-08). |
| Repository | `VentaRepository`, `CajaRepository`, `SalidaCanasteroRepository` y demás repositorios | El arqueo debe sumar ventas en efectivo y rendiciones de la caja. Esas consultas quedan en un solo lugar (`sumarPorFormaPago`, `sumarRecibidoPorCaja`), en vez de repetir SQL en cada servicio donde podría sumarse distinto y descuadrar la caja. |
| DTO (Data Transfer Object) | Clases del paquete `dto` (`VentaRequest`, `ComprobanteDTO`, `UsuarioDTO`, etc.) | Si la API devolviera la entidad `Usuario`, viajaría el `passwordHash` al navegador. Además, el comprobante necesita solo algunos datos de la venta y sus líneas. |
| Strategy | `PagoStrategy` con `PagoEfectivo` y `PagoElectronico`, usadas por `VentaService` | El efectivo exige que el monto cubra el total y calcula vuelto (RN-03); tarjeta y transferencia exigen la referencia y no tienen vuelto (CU-11). Evita condicionales repartidos y permite sumar otra forma de pago sin cambiar el flujo de venta. |
| Inyección de dependencias (IoC) | `VentaService` y `CanasteroService` reciben `CajaService` y `StockService` ya construidos por Spring | La venta y la rendición dependen de una caja abierta. Al inyectar `CajaService`, las pruebas pueden simular una caja cerrada (CP-01, CP-09) sin base de datos y sin abrir ni cerrar una caja real. |

---

## 7. Diagrama de despliegue

![Diagrama de despliegue de ChipeSoft](../diagramas/despliegue.png)

Pensando en la realidad de la chipería, el sistema se instala en el propio local y no depende de servicios en la nube:

- **Servidor de la chipería:** una PC dedicada (puede ser la misma del mostrador) con Windows o Linux. Ejecuta dos procesos: la aplicación `chipesoft.jar` (Spring Boot sobre Java 21, que sirve la API REST y los archivos del frontend) y PostgreSQL 16. Ambos se registran como servicios del sistema operativo para que arranquen solos al encender el equipo y se reinicien ante un fallo (RNF-07).
- **Equipos cliente:** la PC del mostrador (Cajero), un equipo en la cocina (Maestro Chipero) y el equipo del dueño. Solo necesitan un navegador web actualizado; no se instala nada más. Se conectan por la red local de la chipería a `http://<IP-del-servidor>:8080`, hasta 3 al mismo tiempo (RNF-01).
- **Comunicación:** navegador y aplicación usan HTTP en el puerto 8080 (JSON); la aplicación y la base de datos usan JDBC en el puerto 5432, y PostgreSQL solo acepta conexiones desde el propio servidor (`localhost`).
- **Red:** el puerto 8080 se abre únicamente dentro de la red local. Los canasteros no usan el sistema: sus movimientos los registra el Cajero.

Requisitos orientativos del servidor: procesador de 2 núcleos o más, 4 GB de RAM y 20 GB de disco libres.

---
## 8. Plan de pruebas

La estrategia va de lo más chico a lo más grande: primero las reglas aisladas, después la API con la base de datos y por último el uso real. Las pruebas unitarias y de integración se ejecutan antes de integrar cada cambio a `main`; las de aceptación, rendimiento y usabilidad, antes de la entrega del sistema.

| Tipo de prueba | Alcance | Herramientas | Criterio de éxito |
|---|---|---|---|
| Unitarias | Entidades y servicios (vuelto, monto a rendir, efectivo esperado, RN-01 a RN-13), con repositorios simulados | JUnit, Mockito, JaCoCo | 100 % de las pruebas pasan y cobertura de líneas de al menos 70 % en `servicio` y `modelo`. |
| Integración | Controladores, servicios y repositorios sobre PostgreSQL de prueba, con seguridad por rol | Spring Boot Test (MockMvc), JUnit, PostgreSQL; Postman para pruebas manuales | Cada endpoint devuelve el código esperado (200, 201, 400, 401, 403 o 409) y las restricciones de la base se cumplen. |
| Aceptación | Flujos de CU-01 a CU-09 con la dueña y el personal | Guion de casos en planilla | Cada caso de uso se completa siguiendo su especificación, sin errores que impidan terminarlo. |
| Rendimiento | Venta con 3 usuarios simultáneos; reportes con 12 meses de datos | Postman (pruebas de rendimiento) | El 95 % de las ventas en 2 s o menos (RNF-01); reportes en 5 s o menos (RNF-02). |
| Usabilidad | Empleado sin experiencia, con capacitación de hasta 30 minutos | Cronómetro y planilla de observación | Registra una venta de 3 productos en 1 minuto o menos (RNF-05). |

El alcance no incluye pruebas de facturación electrónica ni de pasarelas de pago, que están fuera del proyecto.

**Casos de prueba y su vínculo con el [Análisis](analisis.md):**

| ID | Caso | Caso de uso | Requisito / regla | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Registrar una venta con la caja cerrada | CU-03 | RF-04, RN-01 | Responde 409; no cambia el stock. |
| CP-02 | Vender más unidades que el stock | CU-03 | RF-05, RN-02 | Responde 409; el stock queda igual. |
| CP-03 | Pago en efectivo con monto menor al total | CU-03 | RF-04, RN-03 | Se rechaza y se pide un monto válido. |
| CP-04 | Falla el guardado de la venta después de descontar el stock | CU-03, CU-10 | RNF-08 | No queda venta y el stock vuelve a su valor anterior. |
| CP-05 | Abrir una segunda caja con el mismo cajero | CU-02 | RF-02, RN-04 | Se rechaza. |
| CP-06 | Pedido con seña mayor al total o con fecha anterior a hoy | CU-08 | RF-08, RN-05, RN-06 | Se rechaza y no se agenda. |
| CP-07 | Rendición con devoluciones mayores a lo entregado | CU-07 | RF-07, RN-08 | Se rechaza; la salida sigue pendiente. |
| CP-08 | Cierre de caja con diferencia y sin observación | CU-04 | RF-03, RN-09 | Se rechaza; la caja sigue abierta. |
| CP-09 | Rendición con la caja cerrada | CU-07 | RF-07, RN-13 | Se rechaza; el dinero no entra a ninguna caja. |
| CP-10 | Cada rol intenta entrar a la ruta de otro rol | CU-01 | RF-01 | Responde 403 y no muestra datos. |
| CP-11 | Registrar una horneada de 20 unidades y otra de 0 | CU-05 | RF-05, RN-10 | La primera suma 20 al stock; la segunda se rechaza. |
| CP-12 | Registrar la salida de un canastero y luego una segunda sin rendir | CU-06 | RF-06, RN-12 | La primera descuenta el stock; la segunda se rechaza. |
| CP-13 | Consultar ingresos por día y por semana con datos conocidos | CU-09 | RF-09 | Los totales coinciden con la suma de ventas y rendiciones cargadas. |
| CP-14 | Venta válida en efectivo de 3 productos | CU-03 | RF-04, RNF-04 | Se guarda con fecha y hora, calcula el vuelto y descuenta el stock. |

---

## 9. Stack tecnológico final

Versiones fijadas para iniciar la implementación (consultadas en diciembre de 2026). La última columna compara con la [selección preliminar de la Conceptualización](conceptualizacion.md).

| Componente | Tecnología y versión | Justificación | Cambio respecto a la Conceptualización |
|---|---|---|---|
| Lenguaje del backend | Java 21 LTS (OpenJDK, Eclipse Temurin) | Tipado fuerte para los cálculos de dinero, versión de soporte prolongado y gratuita. | Sin cambio; se fija la versión. |
| Lenguaje del frontend | JavaScript (ES2022), HTML5 y CSS3 | Permite pantallas dinámicas y aprovecha lo ya escrito en el prototipo. | Sin cambio; se fija la versión. |
| Framework del backend | Spring Boot 4.1.3 (Web, Data JPA, Validation) | Reduce la configuración del servidor y del acceso a la base. Se elige la línea 4.1, con parches ya publicados. | Sin cambio; se fija la versión. |
| Framework del frontend | Bootstrap 5.3.9 con estilos propios | Base adaptable a PC y tablet; los estilos propios mantienen la identidad del prototipo. | Se mantiene Bootstrap. El prototipo se hizo solo con CSS propio, que se conserva encima de Bootstrap. |
| Base de datos | PostgreSQL 16 (16.16) | Gratuita, con transacciones, restricciones `CHECK` e índices parciales que usa el diseño. | Sin cambio; se fija la versión. |
| Acceso a datos | Hibernate 7.4 (JPA) | Evita escribir SQL repetitivo para guardar las entidades. | Se agrega: la preliminar no definía cómo acceder a los datos. |
| Migraciones | Flyway 12.4 | Versiona el esquema para que todo el equipo tenga la misma estructura. | Se agrega, para evitar bases distintas entre integrantes. |
| Seguridad | Spring Security 7.1 con BCrypt | Resuelve el control por rol (RF-01) y el hash de contraseñas (RNF-03). | Se agrega a partir de los requisitos del Análisis. |
| Construcción | Maven 3.9.16 | Compila, gestiona dependencias y genera el `.jar`. | Se agrega. |
| Pruebas | JUnit 6.0, Mockito 5.23, MockMvc (Spring Boot Test 4.1.3), JaCoCo 0.8, Postman 12 | Cubren las pruebas y la medición de cobertura de la sección 8. | Se agregan para el plan de pruebas. |
| Control de versiones e integración | Git 2.x, GitHub y GitHub Actions (servicio en la nube) | Flujo de ramas y Pull Requests de `CONTRIBUTING.md`; Actions ejecutará las pruebas en cada Pull Request. | Se agregan para trabajar en equipo. |
| Despliegue | Servidor local con Windows 11 o Ubuntu 24.04 LTS | Funciona aunque falle internet y no tiene costo mensual. | La preliminar preveía una web en una computadora de la chipería; se concreta como servidor en la red local. |

---

[← Anterior: Análisis](analisis.md) · [Volver al inicio](../../index.md)