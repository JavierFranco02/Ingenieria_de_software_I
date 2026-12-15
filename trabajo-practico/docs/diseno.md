---
title: "Diseño"
layout: default
---

[← Volver al inicio](../../index.md)

# Entrega 3 · Diseño

> *Cómo se construirá el sistema: arquitectura y detalle técnico.*

---

## 1. Arquitectura del sistema

**Estilo arquitectónico elegido:** [ej. Arquitectura en capas / Cliente-servidor / Microservicios]

**Diagrama de arquitectura:**

`[Insertar imagen: diagramas/arquitectura.png]`

**Justificación:** [por qué se eligió este estilo para este proyecto]

---

## 2. Diagrama de clases de diseño

`[Insertar imagen: diagramas/clases-diseno.png]`

[Breve descripción de las clases principales, sus responsabilidades y relaciones. Indicar patrones de diseño aplicados dentro de este modelo, si corresponde.]

---

## 3. Diseño de base de datos

**Modelo entidad-relación / diagrama físico:**

`[Insertar imagen: diagramas/modelo-er.png]`

**Diccionario de datos (tablas principales):**

### Tabla: [nombre_tabla]

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | [tipo] | PK | [descripción] |
| [campo2] | [tipo] | [ej. NOT NULL] | [descripción] |
| [campo3] | [tipo] | [ej. FK → otra_tabla] | [descripción] |

*(Repetir para cada tabla principal.)*

**Nivel de normalización alcanzado:** [ej. 3FN — breve justificación]

---

## 4. Diagramas de secuencia de diseño

**Registrar venta (CU-03) — versión técnica:**

![Diagrama de secuencia de diseño: registrar venta](../diagramas/secuencia-diseno-registrar-venta.png)

Cuando el Cajero toca «Confirmar venta», el Frontend envía los datos al servidor (`POST /api/ventas`): qué productos y cuántos, la forma de pago y, según el caso, el monto recibido o el número de comprobante. `VentaController` recibe el pedido y se lo pasa a `VentaService`, que lo atiende dentro de una única transacción, paso a paso:

1. Primero comprueba que haya una caja abierta, preguntándole a `CajaService`. Si no la hay, la venta no sigue (RN-01).
2. Luego recorre cada línea: busca el producto y le pide a `StockService` que descuente las unidades. Si no alcanzan, se frena (RN-02).
3. Después consulta a la estrategia de pago, que revisa el monto recibido y calcula el vuelto, o pide el número de comprobante si el pago es electrónico (RN-03, CU-11).
4. Por último, guarda la venta con todas sus líneas.

Si algo falla en cualquier punto, se deshace todo lo hecho hasta ese momento, de modo que el stock vuelve a quedar como estaba, y el Cajero recibe un mensaje claro (`409 Conflict`). Si todo sale bien, recibe el comprobante interno (`201 Created`). Así nunca queda una venta a medias (RNF-08).

**Registrar devolución y rendición (CU-07) — versión técnica:**

![Diagrama de secuencia de diseño: devolución y rendición de un canastero](../diagramas/secuencia-diseno-rendicion.png)

Al volver el canastero por la tarde, el Cajero ingresa lo que devolvió y el dinero que entregó, y el Frontend lo envía al servidor (`POST /api/canasteros/salidas/{id}/rendicion`). `CanasteroService` atiende el pedido también dentro de una única transacción:

1. Primero obtiene la caja abierta, porque el dinero tiene que entrar a algún lado (RN-13), y la salida pendiente de ese canastero.
2. Le pide a la propia salida que calcule cuánto debía rendir, de acuerdo con lo que entregó y lo que devolvió (RN-07). Si el canastero devolvió más de lo que se llevó, se rechaza (RN-08).
3. Por cada producto devuelto, `StockService` suma las unidades otra vez al stock del mostrador.
4. La salida se da por liquidada con el dinero recibido; si hay diferencia, se exige escribir una observación.
5. Se guarda la salida asociada a la caja, con lo que el dinero recibido pasa a formar parte del efectivo esperado en el arqueo (RN-09).

Igual que en la venta, si alguna regla no se cumple se deshace todo y el Cajero recibe un mensaje claro (`409 Conflict`).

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

**Pantallas y casos de uso:**

| Pantalla | Archivo del prototipo | Caso de uso | Roles |
|---|---|---|---|
| Iniciar sesión | `login.html` | CU-01 | Todos |
| Inicio | `inicio.html` | Apoyo a CU-01 | Todos (según rol) |
| Punto de Venta | `pos.html` | CU-03, CU-11 | Cajero |
| Canasteros | `canasteros.html` | CU-06, CU-07 | Cajero |
| Pedidos | `pedidos.html` | CU-08 | Cajero |
| Cierre de caja | `cierre.html` | CU-04 | Cajero |
| Horneada | `horneada.html` | CU-05 | Maestro Chipero |
| Reportes | `reportes.html` | CU-09 | Dueño |

La apertura de caja (CU-02) se hace desde un diálogo que se abre en la barra superior o desde las pantallas que necesitan una caja abierta.

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| [ej. MVC] | [módulo o capa] | [beneficio que aporta] |
| [ej. Repository] | [módulo o capa] | [beneficio que aporta] |

---

## 7. Diagrama de despliegue

`[Insertar imagen: diagramas/despliegue.png]`

[Descripción de la infraestructura: servidores, servicios, dispositivos cliente y cómo se conectan.]

---

## 8. Plan de pruebas

| Tipo de prueba | Alcance | Criterio de éxito |
|---|---|---|
| Pruebas unitarias | [ej. lógica de negocio en el backend] | [ej. cobertura mínima del 70%] |
| Pruebas de integración | [ej. API ↔ base de datos] | [ej. todos los endpoints responden lo esperado] |
| Pruebas de aceptación | [ej. flujos principales con el usuario real] | [ej. el usuario valida cada caso de uso principal] |

---

## 9. Stack tecnológico final

| Componente | Tecnología confirmada | Justificación final |
|---|---|---|
| Lenguaje de programación | [tecnología] | [justificación] |
| Framework | [tecnología] | [justificación] |
| Base de datos | [tecnología] | [justificación] |
| Otras herramientas | [ej. control de versiones, CI/CD, hosting] | [justificación] |

---

[← Anterior: Análisis](analisis.md)
