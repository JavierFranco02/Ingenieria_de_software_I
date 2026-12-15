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
| RNF-08 Integridad | `@Transactional` en `VentaService` y `CanasteroService`, más restricciones `CHECK` en la base. |
| RNF-09 Costo cero | Todo el stack es de código abierto (sección 9). |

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

**[Nombre del flujo] — versión técnica:**

`[Insertar imagen: diagramas/secuencia-diseno-flujo1.png]`

[Detalle de clases, componentes y mensajes intercambiados.]

---

## 5. Diseño de interfaz de usuario

**[Nombre de la pantalla] — alta fidelidad:**

`[Insertar imagen o enlace a prototipo navegable: diagramas/ui-pantalla1.png]`

**Prototipo navegable (si aplica):** [enlace a Figma / similar]

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| MVC (Modelo-Vista-Controlador) | Backend: `modelo` (entidades), `controlador` (controladores REST); Vista: el frontend en el navegador | Separa los datos, la lógica de entrada y la presentación, de modo que Frontend y Backend avanzan en paralelo. |
| Service Layer (capa de servicios) | Paquete `servicio` | Reúne las reglas de negocio y las transacciones en un solo lugar, independiente de la API y de la base de datos. |
| Repository | Paquete `repositorio` (Spring Data JPA) | Oculta el acceso a PostgreSQL detrás de interfaces; los servicios se pueden probar con repositorios simulados. |
| DTO (Data Transfer Object) | Paquete `dto` | La API no expone las entidades: evita enviar datos de más (como `password_hash`) y permite cambiar la base sin romper el frontend. |
| Strategy | `PagoStrategy` con `PagoEfectivo` y `PagoElectronico` | Cada forma de pago valida y calcula distinto (RN-03, CU-11); agregar otra forma de pago no obliga a modificar `VentaService`. |
| Inyección de dependencias (IoC) | Todo el backend, mediante Spring | Cada clase recibe lo que necesita ya construido, lo que reduce el acoplamiento y facilita las pruebas unitarias. |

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
