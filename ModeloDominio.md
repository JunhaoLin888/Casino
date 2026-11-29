# Casino

## Modelo del Dominio

---

### 1. Entidades y atributos

- **Cliente:** `String DNI`, `String Nombre`, `String Apellidos`, `Date FechaNacimiento`, `int Fichas`, `boolean Vetado`, `double DineroTarjeta`, `boolean Registrado`
- **Empleado:** `String DNI`, `String Nombre`, `String Apellidos`, `Date FechaNacimiento`, `String ROL` *(crupier, limpieza, seguridad, admin)*, `double Salario`
- **Partida:** `String idPartida`, `String hora_inicio`, `String hora_final`
- **Sala:** `String IdSala`, `boolean Privada`, `boolean Abierta`
- **Factura:** `String NumeroFactura`, `float Importe`
- **Bar:** `boolean Abierto`, `double DineroDisponible`
- **Producto:** `String IdProducto`, `String Nombre`, `double PrecioCompra`, `double PrecioVenta`, `int Stock`
- **Mobiliario:** `String Modelo`, `int Cantidad`
- **Juego:** `int NumeroJuego`, `String NombreJuego` *(Ruleta, Poker, Dados, BlackJack)*
- **Mesa:** *(subclase de Juego)* `int NumeroMesa`, `int numeroJugadores`, `double LimiteApuesta`
- **Maquina:** *(subclase de Juego)* `String NumeroMaquina`, `double ApuestaMinima`

> **Nota de modelado:** Ninguna clase incluye listas o arrays procedentes de otras clases como atributos, ya que las asociaciones se representan mediante relaciones y cardinalidades en el diagrama de Modelio.

---

## 2. Tabla de relaciones

| | Entidad Bancaria | Factura | Cliente | Partida | Juego | Sala | Empleado | Bar | Mobiliario | Producto |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entidad Bancaria** | | | 1..* | | | | | | | |
| **Factura** | | | 1 | 0..1 | | | | | | * |
| **Cliente** | 1 | * | | | | | | 0..1 | | |
| **Partida** | | 1..* | | | 1 | | | | | |
| **Juego** | | | | * | | 1..* | | | | |
| **Sala** | | | | | 1 | | 1..* | | * | |
| **Empleado** | | | | | | * | | 0..1 | | |
| **Bar** | | | * | | | | 1..* | | | * |
| **Mobiliario** | | | | | | 1 | | | | |
| **Producto** | | * | | | | | | 1 | | |

---

## 3. Diagrama de clases


```text
                     ┌──────────────────┐
                     │ Entidad Bancaria │
                     └────────┬─────────┘
                              │ 1
                         1..* │
                     ┌────────┴─────┐
                     │   Cliente    │
                     └─┬──────────┬─┘
                     * │          │ 1
            ┌──────────┘          └──────────┐
       0..1 │                                │ *
     ┌──────┴───────┐                 ┌──────┴───────┐
     │     Bar      │                 │   Factura    │
     └─┬──────────┬─┘                 └─┬──────────┬─┘
  0..1 │        1 │                     │ *        │ 1..*
       │          │   ┌──────────────┐  │          │
       │          └───┤   Producto   ├──┘          │
       │            * └──────────────┘ *           │
  1..* │                                           │ 0..1
┌──────┴───────┐                            ┌──────┴───────┐
│   Empleado   │                            │   Partida    │
└──────┬───────┘                            └──────┬───────┘
  1..* │                                           │ *
       │                                           │
     * │                                         1 │
┌──────┴───────┐ 1..*                     1 ┌──────┴───────┐
│     Sala     ├────────────────────────────┤    Juego     │
└──────┬───────┘                            └──────────────┘
     1 │
       │
     * │
┌──────┴───────┐
│  Mobiliario  │
└──────────────┘
```
---

## Explicación relaciones

- **Factura:**
  - **Con Cliente (`1`):** Toda factura pertenece siempre a un único cliente.
  - **Con Partida (`0..1`):** Una factura puede reservar plaza como máximo en una partida, o en ninguna si solo corresponde a consumiciones del bar.
  - **Con Producto (`*`):** Una factura puede incluir cero o varios productos del bar.

- **Cliente:**
  - **Con Factura (`*`):** Un cliente puede generar cero o varias facturas a lo largo de su estancia.
  - **Con Bar (`0..1`):** Un cliente puede acudir opcionalmente al único bar del casino.

- **Partida:**
  - **Con Factura (`1..*`):** Toda partida necesita al menos una factura asociada correspondiente a los clientes que participan en ella.
  - **Con Juego (`1`):** Cada partida se desarrolla en torno a un único juego.

- **Juego:**
  - **Con Partida (`*`):** De un mismo juego pueden desarrollarse cero o varias partidas.
  - **Con Sala (`1..*`):** Un juego se ofrece en al menos una sala y puede estar disponible en varias salas distintas *(además de especializarse por herencia en `Mesa` y `Maquina`)*.

- **Sala:**
  - **Con Juego (`1`):** Cada sala está destinada exclusivamente a un único juego.
  - **Con Empleado (`1..*`):** Toda sala debe estar atendida por al menos un empleado.
  - **Con Mobiliario (`*`):** Una sala puede contener cero o varios tipos de mobiliario.

- **Empleado:**
  - **Con Sala (`*`):** Un empleado puede estar asignado a cero o varias salas.
  - **Con Bar (`0..1`):** Un empleado puede estar asignado o no al único bar del casino.

- **Bar:**
  - **Con Cliente (`*`):** El bar puede atender a cero o varios clientes.
  - **Con Empleado (`1..*`):** El bar debe estar atendido por al menos un empleado.
  - **Con Producto (`*`):** El bar gestiona un catálogo de cero o varios productos.

- **Mobiliario:**
  - **Con Sala (`1`):** Cada registro de mobiliario pertenece a una única sala concreta.

- **Producto:**
  - **Con Factura (`*`):** Un mismo producto puede aparecer en cero o múltiples facturas distintas.
  - **Con Bar (`1`):** Cada producto pertenece al inventario del único bar del casino.
 
- **EntidadBancaria:**
  - **Con Cliente (`1..*`):** Una entidad bancaria gestiona las tarjetas de uno o varios clientes registrados en el casino.

---

### 4. Restricciones de integridad

1. **Unicidad de DNI:** El atributo `DNI` es único e irrepetible tanto para cada `Cliente` como para cada `Empleado`.
2. **Unicidad de identificadores:** Los atributos `idPartida`, `IdSala`, `NumeroFactura`, `IdProducto`, `NumeroJuego`, `NumeroMesa` y `NumeroMaquina` son únicos dentro de sus respectivas entidades.
3. **Mayoría de edad:** Todo `Cliente` y `Empleado` debe ser mayor de edad según su `FechaNacimiento`.
4. **Control de vetos:** Un `Cliente` con `Vetado = true` no puede reservar plaza ni participar en ninguna `Partida` ni utilizar máquinas.
5. **Participación simultánea:** Un `Cliente` solo puede participar en una única `Partida` activa a la vez (controlado a través de sus facturas activas).
6. **Coherencia horaria:** En toda `Partida`, `hora_final` debe ser siempre posterior a `hora_inicio`.
7. **Saldo y autorización bancaria para fichas:** Todo `Cliente` debe estar asociado a una única `EntidadBancaria` válida; si la `EntidadBancaria` no autoriza la operación por `DineroTarjeta` insuficiente, el `Cliente` no puede comprar `Fichas`.
8. **Un juego por sala:** Cada `Sala` aloja partidas de un único `Juego`. (`Bar` es una entidad independiente y no cuenta como sala).
9. **Salas cerradas:** Una `Sala` con `Abierta = false` no puede tener ninguna `Partida` en curso.
10. **Acceso a salas privadas:** Solo los clientes autorizados expresamente por el `Admin` (y que no estén vetados) pueden reservar plaza en una `Sala` con `Privada = true`.
11. **Límites en mesas y máquinas:** En una `Mesa`, el número de clientes simultáneos no puede superar `numeroJugadores` (`> 0`), y tanto `LimiteApuesta` como `ApuestaMinima` en `Maquina` deben ser valores positivos (`> 0`).
12. **Stock y precios en el bar:** El `Stock` de cada `Producto` y el `DineroDisponible` del `Bar` no pueden ser negativos (`>= 0`).

---

### 5. Requisitos de retención de datos

- **Cliente:** Se conservan los datos del cliente mientras permanezca registrado (`Registrado = true`). Cuando se da de baja, se eliminan sus datos personales, salvo que figure como vetado (`Vetado = true`), en cuyo caso se conservan para impedir su reingreso.
- **Empleado:** Se conservan los datos del empleado mientras mantenga relación laboral activa con el casino.
- **Partida y Factura:** Tanto la `Partida` como las `Factura` asociadas se conservan durante todo el desarrollo de la partida (para controlar quién participa y cumplir la restricción de una partida simultánea por cliente) y se mantienen o archivan una vez finalizada la partida según normativa de facturación.
- **Sala, Juego (Mesa y Maquina) y Bar:** Se mantienen de forma permanente mientras estén dados de alta en el casino, actualizando dinámicamente su estado (`Abierta`, `Privada`, `Abierto`, `DineroDisponible`) o configuración (`numeroJugadores`, `LimiteApuesta`, `ApuestaMinima`).
- **Producto:** Se conserva en el inventario del `Bar` mientras forme parte del catálogo, actualizando su `Stock` con cada venta o reposición.
- **Mobiliario:** Se guarda el registro de cada `Modelo` junto con su `Cantidad` y la `Sala` a la que pertenece, actualizándose cuando se reubica o retira equipamiento.
