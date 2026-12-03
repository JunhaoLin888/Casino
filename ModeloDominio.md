# Casino

## Modelo del Dominio

---

### 1. Entidades y atributos

- **Cliente:** `String DNI`, `String Nombre`, `String Apellidos`, `Date FechaNacimiento`, `int Fichas`, `boolean Vetado`, `double DineroTarjeta`, `boolean Registrado`
- **Empleado:** `String DNI`, `String Nombre`, `String Apellidos`, `Date FechaNacimiento`, `String ROL` *(crupier, limpieza, seguridad, admin, camarero)*, `double Salario`
- **Partida:** `String idPartida`, `String hora_inicio`, `String hora_final`
- **Sala:** `String IdSala`, `boolean Privada`, `boolean Abierta`
- **Factura:** `String NumeroFactura`, `float Importe`
- **Bar:** `boolean Abierto`, `double DineroDisponible`
- **Producto:** `String IdProducto`, `String Nombre`, `double PrecioCompra`, `double PrecioVenta`, `int Stock`
- **Mobiliario:** `String Modelo`, `int Cantidad`
- **Juego:** `int NumeroJuego`, `String NombreJuego` *(Ruleta, Poker, Dados, BlackJack, Tragaperras)*
- **Mesa:** `int NumeroMesa`, `int numeroJugadores`, `double LimiteApuesta`
- **Maquina:** `String NumeroMaquina`, `double ApuestaMinima`, `double LimiteApuesta`

-**Apuesta:** `String idapuesta`, `int importe`, `int premio`, `boolean premioPagado`

> **Nota de modelado:** Ninguna clase incluye listas o arrays procedentes de otras clases como atributos, ya que las asociaciones se representan mediante relaciones y cardinalidades en el diagrama de Modelio. `Juego` actúa como catálogo de tipos de juego, mientras que `Mesa` y `Maquina` son entidades independientes asociadas a una `Sala` y a un `Juego`.

---

## 2. Tabla de relaciones

| | Factura | Cliente | Partida | Juego | Sala | Mesa | Maquina | Empleado | Bar | Mobiliario | Producto | Apuesta |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Factura** | | 1 | 0..1 | | | | | | | | * | |
| **Cliente** | * | | | | * | | | | 0..1 | | | * |
| **Partida** | 1..* | | | 1 | | 1 | | | | 1 | | * |
| **Juego** | | | * | | 0..* | 0..* | 0..* | | | | | |
| **Sala** | | * | | 1 | | 0..* | 0..* | 1..* | | * | | |
| **Mesa** | | | 0..* | 1 | 1 | | | | | | | |
| **Maquina** | | | | 1 | 1 | | | | | | | |
| **Empleado** | | | | | * | | | | 0..1 | | | |
| **Bar** | | * | | | | | | 1..* | | | * | |
| **Mobiliario** | | | 0..1 | | 1 | | | | | | | |
| **Producto** | * | | | | | | | | 1 | | | |
| **Apuesta** | | 1 | 1 | | | | | | | | | |

---

## 3. Diagrama de clases

```text
                       * ┌──────────────┐
 ┌───────────────────────┤   Cliente    ├────────────────────────────────────┐
 │                       └─┬──────────┬─┘ 1                                  │
 │                       * │          │ 1                                    │
 │              ┌──────────┘          └──────────┐                           │
 │         0..1 │                                │ *                         │
 │       ┌──────┴───────┐                 ┌──────┴───────┐                   │
 │       │     Bar      │                 │   Factura    │                   │
 │       └─┬──────────┬─┘                 └─┬──────────┬─┘                   │
 │    0..1 │        1 │                     │ *        │ 1..*                │
 │         │          │   ┌──────────────┐  │          │                     │
 │         │          └───┤   Producto   ├──┘          │                     │
 │         │            * └──────────────┘ *           │                     │
 │    1..* │                                           │ 0..1                │ *
 │  ┌──────┴───────┐                            ┌──────┴───────┐      ┌──────┴───────┐
 │  │   Empleado   │                            │   Partida    ├──────┤   Apuesta    │
 │  └──────┬───────┘                            └─┬──────┬───┬─┘1    *└──────────────┘
 │    1..* │                                 0..* │    * │   │ 0..1
 │         │                      ┌───────────────┘      │   └─────┐
 │       * │                    1 │                      │         │
 │* ┌──────┴───────┐       ┌──────┴───────┐              │         │
 └──┤     Sala     ├───────┤     Mesa     ├───────────┐  │         │
    └─┬────┬─────┬─┘1  0..*└──────────────┘ 0..*      │  │         │
    1 │0..*│   1 │                                    │  │         │
      │    │     │0..*┌──────────────┐ 0..*           │  │         │
      │    │     └────┤   Maquina    ├──────────┐     │  │         │
      │    │          └──────────────┘          │     │  │         │
      │    │                                  1 │   1 │  │1        │
      │    │     1                           ┌──┴─────┴──┴─────┐   │
      │    └─────────────────────────────────┤      Juego      │   │
      │                                      └─────────────────┘   │
    * │                                                            │
    ┌─┴────────────┐ 1                                             │
    │  Mobiliario  ├───────────────────────────────────────────────┘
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
  - **Con Apuesta (`0..*`):** Un cliente puede hacer muchas o ninguna apuesta.
  - **Con Sala (`0..*`):** Un cliente está autorizado en ninguna o muchas salas.

- **Partida:**
  - **Con Factura (`1..*`):** Toda partida necesita al menos una factura asociada correspondiente a los clientes que participan en ella.
  - **Con Juego (`1`):** Cada partida se desarrolla en torno a un único juego.
  - **Con Mesa (`1`):** Cada partida se disputa en una única mesa concreta, cuyo atributo `numeroJugadores` determina las plazas disponibles para reservar.
  - **Con Apuesta (`0..*`):** Cada partida puede tener ninguna o varias depedniendo de los clientes.
  - **Con Mobiliario (`1`):** Una partida se juega en una única mesa.

- **Juego:**
  - **Con Partida (`*`):** De un mismo juego pueden desarrollarse cero o varias partidas.
  - **Con Sala (`0..*`):** Un juego puede darse de alta sin estar asignado todavía a ninguna sala, o estar disponible en una o varias salas distintas.
  - **Con Mesa (`0..*`):** Un juego puede tener asociadas cero o varias mesas físicas.
  - **Con Maquina (`0..*`):** Un juego puede tener asociadas cero o varias máquinas físicas.

- **Sala:**
  - **Con Juego (`1`):** Cada sala está destinada exclusivamente a un único juego.
  - **Con Mesa (`0..*`):** Una sala puede contener cero o varias mesas.
  - **Con Maquina (`0..*`):** Una sala puede contener cero o varias máquinas.
  - **Con Empleado (`1..*`):** Toda sala debe estar atendida por al menos un empleado.
  - **Con Mobiliario (`*`):** Una sala puede contener cero o varios tipos de mobiliario.
  - **Con Cliente (`*`):** Una sala tiene ningún o muchos clientes autorizados.

- **Mesa:**
  - **Con Sala (`1`):** Cada mesa está ubicada en una única sala.
  - **Con Juego (`1`):** Cada mesa está asociada a un único juego de mesa.
  - **Con Partida (`0..*`):** En una mesa pueden desarrollarse cero o varias partidas a lo largo del tiempo.

- **Maquina:**
  - **Con Sala (`1`):** Cada máquina está ubicada en una única sala.
  - **Con Juego (`1`):** Cada máquina está asociada a un único juego (por ejemplo, `Tragaperras`).

- **Empleado:**
  - **Con Sala (`*`):** Un empleado puede estar asignado a cero o varias salas.
  - **Con Bar (`0..1`):** Un empleado puede estar asignado o no al único bar del casino.

- **Bar:**
  - **Con Cliente (`*`):** El bar puede atender a cero o varios clientes.
  - **Con Empleado (`1..*`):** El bar debe estar atendido por al menos un empleado.
  - **Con Producto (`*`):** El bar gestiona un catálogo de cero o varios productos.

- **Mobiliario:**
  - **Con Sala (`1`):** Cada registro de mobiliario pertenece a una única sala concreta.
  - **Con Partida (`1`):** Una mesa tiene ninguna o una partida.


- **Producto:**
  - **Con Factura (`*`):** Un mismo producto puede aparecer en cero o múltiples facturas distintas.
  - **Con Bar (`1`):** Cada producto pertenece al inventario del único bar del casino.
- **Apuesta:**
  - **Con Cliente (`1`):** Una apuesta solo puede y debe ser hecha por un único cliente 
  - **Con Partida (`1`):** Una apuesta solo puede y debe pertenecer a una partida.

---

### 4. Restricciones de integridad

1. **Unicidad de DNI:** El atributo `DNI` es único e irrepetible tanto para cada `Cliente` como para cada `Empleado`.
2. **Unicidad de identificadores:** Los atributos `idPartida`, `IdSala`, `NumeroFactura`, `IdProducto`, `NumeroJuego`, `NumeroMesa`, `NumeroMaquina` e `idApuesta` son únicos dentro de sus respectivas entidades.
3. **Mayoría de edad:** Todo `Cliente` y `Empleado` debe ser mayor de edad según su `FechaNacimiento`.
4. **Control de vetos:** Un `Cliente` con `Vetado = true` no puede comprar `Fichas`, reservar plaza, participar en ninguna `Partida` ni realizar apuestas. La prohibición de usar máquinas es una norma operativa del casino que el sistema no comprueba.
5. **Participación simultánea:** Un `Cliente` solo puede participar en una única `Partida` a la vez (controlado a través de sus facturSSas).
6. **Coherencia horaria:** En toda `Partida`, `hora_final` debe ser siempre posterior a `hora_inicio`.
7. **Saldo para fichas:** Un `Cliente` con `DineroTarjeta` insuficiente no puede comprar `Fichas`.
8. **Un juego por sala y coherencia con mesas/máquinas:** Cada `Sala` aloja un único `Juego` (`Bar` es una entidad independiente y no cuenta como sala). Toda `Mesa`, `Maquina` o `Partida` ubicada en una `Sala` debe estar asociada al mismo `Juego` que dicha sala.
9. **Salas cerradas:** Una `Sala` con `Abierta = false` no puede tener ninguna `Partida` en curso.
10. **Acceso a salas privadas:** Solo los clientes autorizados expresamente por el `Admin` (y que no estén vetados) pueden reservar plaza en una `Sala` con `Privada = true`.
11. **Plazas y límites en mesas y máquinas:** Las plazas disponibles para reservar en una `Partida` (caso de uso 3.2.1.5) vienen determinadas por el atributo `numeroJugadores` (`> 0`) de su `Mesa` asociada; el número de clientes simultáneos en una partida nunca puede superar dicho límite. Asimismo, `LimiteApuesta` en `Mesa`, y tanto `ApuestaMinima` como `LimiteApuesta` en `Maquina`, deben ser valores positivos (`> 0`), cumpliendo `ApuestaMinima <= LimiteApuesta`.
12. **Stock y precios en el bar:** El `Stock` de cada `Producto` y el `DineroDisponible` del `Bar` no pueden ser negativos (`>= 0`).
13. **En apuestas:** Los atributos `premio` e `importe` no pueden ser negativos (`> 0`), `importe` no pueden ser superior a lo permitido (`<= LimiteApuesta`), su`Cliente` no puede estar vetado (`Vetado== false`).

---

### 5. Requisitos de retención de datos

- **Cliente:** Se conservan los datos del cliente mientras permanezca registrado (`Registrado = true`). Cuando se da de baja, se eliminan sus datos personales, salvo que figure como vetado (`Vetado = true`), en cuyo caso se conservan para impedir su reingreso.
- **Empleado:** Se conservan los datos del empleado mientras mantenga relación laboral activa con el casino.
- **Partida y Factura:** Tanto la `Partida` como las `Factura` asociadas se conservan durante todo el desarrollo de la partida (para controlar quién participa y cumplir la restricción de una partida simultánea por cliente) y se mantienen o archivan una vez finalizada la partida según normativa de facturación.
- **Sala, Juego, Mesa, Maquina y Bar:** Se mantienen de forma permanente mientras estén dados de alta en el casino, actualizando dinámicamente su estado (`Abierta`, `Privada`, `Abierto`, `DineroDisponible`) o configuración (`numeroJugadores`, `LimiteApuesta`, `ApuestaMinima`).
- **Producto:** Se conserva en el inventario del `Bar` mientras forme parte del catálogo, actualizando su `Stock` con cada venta o reposición.
- **Mobiliario:** Se guarda el registro de cada `Modelo` junto con su `Cantidad` y la `Sala` a la qu
