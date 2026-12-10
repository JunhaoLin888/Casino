# Casino

## Modelo del Dominio

---

### 1. Entidades y atributos

- **Cliente:** `String dni`, `String nombre`, `String apellidos`, `Date fechaNacimiento`, `int fichas`, `boolean vetado`, `double dineroTarjeta`, `boolean registrado`
- **Empleado:** `String dni`, `String nombre`, `String apellidos`, `Date fechaNacimiento`, `String rol` *(crupier, limpieza, seguridad, admin, camarero)*, `double salario`, `boolean activo`
- **Partida:** `String idPartida`, `Date hora_inicio`, `Date hora_final`, `String estado` *(programada, activa, finalizada)*
- **Sala:** `String idSala`, `boolean privada`, `boolean abierta` 
- **Factura:** `String numeroFactura`, `double importe`, `String tipo`, `boolean cobrada`
- **Bar:** `boolean abierto`, `double dineroDisponible`
- **Producto:** `String idProducto`, `String nombre`, `double precioCompra`, `double precioVenta`, `int stock`
- **Mobiliario:** `String modelo`, `int cantidad`
- **Juego:** `int numeroJuego`, `String nombreJuego` *(Ruleta, Poker, Dados, BlackJack, Tragaperras)*
- **Mesa:** `int numeroMesa`, `int numeroJugadores`, `int limiteApuesta`
- **Maquina:** `int numeroMaquina`, `int apuestaMinima`, `int limiteApuesta`
- **Apuesta:** `String idApuesta`, `int fichas`, `int premio`, `boolean premioPagado`

> **Nota de modelado:** Ninguna clase incluye listas o arrays procedentes de otras clases como atributos, ya que las asociaciones se representan mediante relaciones y cardinalidades en el diagrama de Modelio. `Juego` actúa como catálogo de tipos de juego, mientras que `Mesa` y `Maquina` son entidades independientes asociadas a una `Sala` y a un `Juego`.

---

## 2. Tabla de relaciones

| | Factura | Cliente | Partida | Juego | Sala | Mesa | Maquina | Empleado | Bar | Mobiliario | Producto | Apuesta |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Factura** | | 1 | 0..1 | | | | | | | | * | |
| **Cliente** | * | | | | * | | | | 0..1 | | | * |
| **Partida** | 0..* | | | 1 | | 1 | | | |  | | * |
| **Juego** | | | * | | 0..* | 0..* | 0..* | | | | | |
| **Sala** | | * | | 0..1 | | 0..* | 0..* | * | | * | | |
| **Mesa** | | | 0..* | 1 | 1 | | | | | | | |
| **Maquina** | | | | 1 | 1 | | | | | | | |
| **Empleado** | | | | | * | | | | 0..1 | | | |
| **Bar** | | * | | | | | | 1..* | | | * | |
| **Mobiliario** | | | | | 1 | | | | | | | |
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
 │    0..1 │        1 │                     │ *        │ 0..*                │
 │         │          │   ┌──────────────┐  │          │                     │
 │         │          └───┤   Producto   ├──┘          │                     │
 │         │            * └──────────────┘ *           │                     │
 │    1..* │                                           │ 0..1                │ *
 │  ┌──────┴───────┐                            ┌──────┴───────┐      ┌──────┴───────┐
 │  │   Empleado   │                            │   Partida    ├──────┤   Apuesta    │
 │  └──────┬───────┘                            └─┬──────┬───┬─┘1    *└──────────────┘
 │       * │                                 0..* │    * │   
 │         │                      ┌───────────────┘      │   
 │       * │                    1 │                      │         
 │* ┌──────┴───────┐       ┌──────┴───────┐              │         
 └──┤     Sala     ├───────┤     Mesa     ├───────────┐  │         
    └─┬────┬─────┬─┘1  0..*└──────────────┘ 0..*      │  │         
    1 │0..*│   1 │                                    │  │         
      │    │     │0..*┌──────────────┐ 0..*           │  │         
      │    │     └────┤   Maquina    ├──────────┐     │  │         
      │    │          └──────────────┘          │     │  │         
      │    │                                  1 │   1 │  │1        
      │    │     0..1                        ┌──┴─────┴──┴─────┐   
      │    └─────────────────────────────────┤      Juego      │   
      │                                      └─────────────────┘   
    * │                                                            
    ┌─┴────────────┐                                              
    │  Mobiliario  ├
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
  - **Con Factura (`0..*`):** Toda partida puede tener cero o varias facturas asociadas correspondiente a los clientes que participan en ella.
  - **Con Juego (`1`):** Cada partida se desarrolla en torno a un único juego.
  - **Con Mesa (`1`):** Cada partida se disputa en una única mesa concreta, cuyo atributo `numeroJugadores` determina las plazas disponibles para reservar.
  - **Con Apuesta (`0..*`):** Cada partida puede tener ninguna o varias dependiendo de los clientes.

- **Juego:**
  - **Con Partida (`*`):** De un mismo juego pueden desarrollarse cero o varias partidas.
  - **Con Sala (`0..*`):** Un juego puede darse de alta sin estar asignado todavía a ninguna sala, o estar disponible en una o varias salas distintas.
  - **Con Mesa (`0..*`):** Un juego puede tener asociadas cero o varias mesas físicas.
  - **Con Maquina (`0..*`):** Un juego puede tener asociadas cero o varias máquinas físicas.

- **Sala:**
  - **Con Juego (`0..1`):** Una sala puede no tener juego asignado mientras es nueva. Una vez asignado, la sala queda destinada exclusivamente a ese único juego.
  - **Con Mesa (`0..*`):** Una sala puede contener cero o varias mesas.
  - **Con Maquina (`0..*`):** Una sala puede contener cero o varias máquinas.
  - **Con Empleado (`*`):** Toda sala puede estar atendida por cero o varios empleados.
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
4. **Control de vetos:** Un `Cliente` con `Vetado = true` no puede reservar plaza ni participar en ninguna `Partida`. Además, por norma del casino, no podrá utilizar máquinas; el sistema no registra el uso de máquinas, por lo que esta norma la aplica el personal de seguridad.
5. **Participación simultánea:** Un `Cliente` solo puede participar en una única `Partida` no finalizada a la vez, es decir, desde que la reserva hasta que finaliza. Se controla a través de sus `Factura` asociadas a una `Partida` (las de compra de fichas y las del bar no cuentan).
6. **Coherencia horaria:** En toda `Partida` finalizada, `hora_final` debe ser siempre posterior a `hora_inicio`.
7. **Saldo para fichas:** Un `Cliente` con `DineroTarjeta` insuficiente no puede comprar `Fichas`.
8. **Un juego por sala y coherencia con mesas/máquinas:** Cada `Sala` aloja como máximo un `Juego` (`Bar` es una entidad independiente y no cuenta como sala). Toda `Mesa`, `Maquina` o `Partida` ubicada en una `Sala` debe estar asociada al mismo `Juego` que dicha sala.
9. **Salas cerradas:** Una `Sala` con `Abierta = false` no puede tener ninguna `Partida` en con `estado = activa` .
10. **Acceso a salas privadas:** Solo los clientes autorizados expresamente por el `Admin` (y que no estén vetados) pueden reservar plaza en una `Sala` con `Privada = true`.
11. **Plazas y límites en mesas y máquinas:** Las plazas disponibles para reservar en una `Partida` (caso de uso 3.2.1.5) vienen determinadas por el atributo `numeroJugadores` (`> 0`) de su `Mesa` asociada; el número de clientes simultáneos en una partida nunca puede superar dicho límite. Asimismo, `LimiteApuesta` en `Mesa`, y tanto `ApuestaMinima` como `LimiteApuesta` en `Maquina`, deben ser valores positivos (`> 0`), cumpliendo `ApuestaMinima <= LimiteApuesta`.
12. **Stock y precios en el bar:** El `Stock` de cada `Producto` y el `DineroDisponible` del `Bar` no pueden ser negativos (`>= 0`).
13. **En apuestas:** El valor de `fichas` de una `Apuesta` debe ser mayor que 0 (`> 0`) y no puede superar el `LimiteApuesta` de la `Mesa` de su `Partida`. El `premio` no puede ser negativo (`>= 0`), y vale 0 mientras no se haya pagado. El `Cliente` de la apuesta no puede estar vetado (`Vetado = false`). Una `Apuesta` solo puede tener su premio pagado una vez (`premioPagado`).
14. **En facturas:** El `tipo` de una `factura` debe ser uno de los valores registrados: `compra de fichas`, `partida` o `bar`. Solo las `facturas` de `tipo` `partida` están asociadas a una `partida`.
15. **En facturas:** Una `factura` de `bar` solo puede cobrarse una vez: `cobrada` pasa de false a true y no puede volver a cobrarse. 

---

### 5. Requisitos de retención de datos

- **Cliente:** Se conservan los datos del cliente mientras permanezca registrado (`Registrado = true`). Cuando se da de baja, se eliminan sus datos personales, salvo que figure como vetado (`Vetado = true`), en cuyo caso se conservan para impedir su reingreso.
- **Empleado:** Se conservan los datos del empleado mientras mantenga relación laboral activa con el casino.
- **Partida:** Se conserva desde que se programa y durante todo su desarrollo (`programada` → `activa` → `finalizada`), para controlar quién participa y cumplir la restricción de una partida no finalizada por cliente. Una vez finalizada, se archiva como registro histórico, porque de ella dependen sus `Factura` y sus `Apuesta`, que deben conservarse. Una `Mesa` retirada no implica borrar sus partidas.
- **Factura:** Se conserva siempre, sea de reserva, de compra de fichas o del bar. Una vez emitida no se modifica. Se mantiene durante el plazo que exija la normativa de facturación, también después de que finalice su `Partida` y aunque el `Cliente` se dé de baja, conservando solo los datos imprescindibles por obligación legal. Las facturas de reserva dejan de contar para la restricción de participación simultánea cuando su partida finaliza, pero no se borran.
- **Sala, Juego, Mesa, Maquina y Bar:** Se mantienen de forma permanente mientras estén dados de alta en el casino, actualizando dinámicamente su estado (`Abierta`, `Privada`, `Abierto`, `DineroDisponible`) o configuración (`numeroJugadores`, `LimiteApuesta`, `ApuestaMinima`).
- **Producto:** Se conserva en el inventario del `Bar` mientras forme parte del catálogo, actualizando su `Stock` con cada venta o reposición.
- **Mobiliario:** Se guarda el registro de cada `Modelo` junto con su `Cantidad` y la `Sala` a la que pertenece mientras siga dado de alta en esa sala, actualizando la cantidad con cada modificación. Cuando se da de baja (por ejemplo, por rotura o desuso), deja de estar registrado, y se conserva el historial de cambios cuando sea necesario.
- **Apuesta:** Se conserva mientras dure la `Partida` a la que pertenece, para controlar el límite de apuesta y que su premio no se pague dos veces (`premioPagado`). Una vez finalizada la partida, se mantiene o archiva durante el plazo que exija la normativa aplicable, junto con su `Factura`. Si el `Cliente` se da de baja, la apuesta se conserva igualmente, pero conservando solo los datos imprescindibles por obligación legal (salvo que figure como vetado).
