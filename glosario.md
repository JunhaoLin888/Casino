# Casino

## Glosario

- **Cliente:** Sujeto que participa en partidas de mesa, compra fichas y consume opcionalmente los servicios del bar del casino.
  - **dni:** Número de identificación único del cliente.
  - **nombre:** Nombre del cliente (se puede repetir).
  - **apellidos:** Apellidos del cliente (se pueden repetir).
  - **fechaNacimiento:** Día, mes y año de nacimiento del cliente.
  - **fichas:** Crédito válido para jugar partidas en el casino. Las fichas se obtienen pagando dinero real con la tarjeta de crédito/débito de cada cliente.
  - **vetado:** Indica si un cliente ha sido expulsado del casino o no.
  - **dineroTarjeta:** Dinero disponible en la tarjeta de crédito/débito del cliente. Si el saldo es insuficiente, el cliente no podrá comprar fichas.
  - **registrado:** Estado de un cliente dado de alta en el sistema del casino, lo que le permite acceder a sus servicios y participar en partidas mientras no esté vetado. Al darse de baja, sus datos personales se eliminan del sistema (salvo que figure como vetado).

- **Empleado:** Sujeto que trabaja en el casino y realiza la actividad definida por su rol.
  - **dni:** Número de identificación único del empleado.
  - **nombre:** Nombre del empleado (se puede repetir).
  - **apellidos:** Apellidos del empleado (se pueden repetir).
  - **fechaNacimiento:** Día, mes y año de nacimiento del empleado.
  - **rol:** Papel que desempeña cada empleado:
    - **Limpieza:** Rol que desempeña un empleado cuyo objetivo es eliminar la suciedad, el polvo, las manchas, los residuos y los malos olores del casino (no interactúa con el sistema en esta versión).
    - **Seguridad:** Rol que desempeña un empleado cuyo objetivo es proteger a las personas, los bienes y los inmuebles frente a riesgos o delitos; en el sistema aplica vetos a clientes.
    - **Crupier:** Rol que desempeña un empleado cuyo objetivo es dirigir y moderar los juegos de mesa del casino y registrar apuestas y premios.
    - **Admin:** Rol que desempeña un empleado cuyo objetivo es administrar, supervisar y gestionar el funcionamiento general del casino, sus salas y los datos del sistema.
    - **Camarero:** Rol que desempeña un empleado cuyo objetivo es atender el bar, vender productos y cobrar las consumiciones.
  - **salario:** Paga mensual que recibe un empleado por su trabajo.
  - **activo:** Indica si el empleado mantiene relación laboral activa con el casino o ha sido dado de baja.

- **Partida:** Periodo en el que se desarrolla un juego en una mesa concreta con uno o más clientes.
  - **idPartida:** Número de identificación único de cada partida.
  - **hora_inicio:** Hora en la que empieza la partida.
  - **hora_final:** Hora en la que finaliza la partida.
  - **estado:** Situación actual de la partida (`programada`, `activa` o `finalizada`).

- **Sala:** Lugar del casino destinado a un único juego, en el que se ubican sus mesas o máquinas y se desarrollan las partidas correspondientes.
  - **idSala:** Número de identificación único de cada sala.
  - **privada:** Indica si una sala es exclusiva del casino y requiere autorización del Admin para reservar plaza.
  - **abierta:** Indica si la sala está abierta o no.

- **Factura:** Documento que genera el sistema al comprar fichas, reservar una partida o registrar consumiciones del bar.
  - **numeroFactura:** Número de identificación único de cada factura.
  - **importe:** Monto total de dinero de la factura.
  - **tipo:** Categoría de la factura (`compra de fichas`, `partida` o `bar`).
  - **cobrada:** Indica si la factura ya ha sido cobrada (`true`) o está pendiente de cobro (`false`), evitando cobrar dos veces una misma consumición del bar.

- **Bar:** Zona del casino donde se consumen bebidas y otros productos.
  - **abierto:** Indica si el bar está abierto o no.
  - **dineroDisponible:** Cantidad de dinero con la que cuenta el bar para gestionar sus operaciones y la reposición de productos.

- **Producto:** Bebida o artículo disponible para su venta y consumo en el bar del casino.
  - **idProducto:** Número o código de identificación único de cada producto.
  - **nombre:** Nombre de la bebida o producto.
  - **precioCompra:** Coste unitario al que el casino adquiere el producto para su inventario.
  - **precioVenta:** Precio unitario al que se vende el producto a los clientes en el bar.
  - **stock:** Cantidad de unidades disponibles de ese producto en el bar.

- **Mobiliario:** Muebles y equipamiento del casino.
  - **modelo:** Tipo de mueble.
  - **cantidad:** Número de muebles de cada modelo.

- **Juego:** Catálogo de tipos de actividad de juego que ofrece el casino, ya sea en mesa o en máquina.
  - **numeroJuego:** Número de identificación único de cada juego.
  - **nombreJuego:** Identifica uno de los siguientes juegos:
    - **Ruleta:** Juego que consiste en predecir en qué casilla numerada caerá una bola tras girar dentro de una rueda horizontal.
    - **Poker:** Juego de cartas y estrategia cuyo objetivo principal es ganar el bote formando la mejor combinación de cinco cartas o logrando que los demás clientes se retiren.
    - **Dados:** Juego que consiste en apostar al resultado de lanzar dos dados en una mesa especial.
    - **BlackJack:** Juego que consiste en competir directamente contra el crupier para sumar 21 puntos o acercarse lo máximo posible sin pasarse.
    - **Tragaperras:** Juego de azar en máquina en el que el cliente apuesta para girar carretes y obtener premio al alinear combinaciones ganadoras.

- **Mesa:** Estación física de juego ubicada en una sala, asociada a un juego de mesa concreto y dirigida por un crupier dentro del casino.
  - **numeroMesa:** Número de identificación único de cada mesa.
  - **numeroJugadores:** Número máximo de clientes que pueden participar simultáneamente en la mesa; determina las plazas disponibles para reservar en una partida.
  - **limiteApuesta:** Cantidad máxima de fichas que se permite apostar en la mesa.

- **Maquina:** Dispositivo físico de juego ubicado en una sala y asociado a un juego del casino. El sistema gestiona su catálogo y configuración, pero no ejecuta su juego ni registra las jugadas en máquina.
  - **numeroMaquina:** Código o identificador único de cada máquina.
  - **apuestaMinima:** Cantidad mínima necesaria para realizar una jugada en la máquina.
  - **limiteApuesta:** Cantidad máxima que se permite apostar en la máquina.

- **Apuesta:** Registro económico de las fichas que un cliente apuesta en una partida de mesa y del premio que obtiene, cuyo importe anota el crupier cuando la jugada termina fuera del sistema.
  - **idApuesta:** Código o identificador único de cada apuesta.
  - **fichas:** Cantidad de fichas apostadas por el cliente; debe ser mayor que 0 y no superar el `limiteApuesta` de la mesa de la partida.
  - **premio:** Cantidad de fichas obtenidas como ganancia en la apuesta; no puede ser negativo y vale 0 mientras no se haya pagado.
  - **premioPagado:** Indica si el premio de la apuesta ya ha sido abonado al cliente, evitando que pueda pagarse más de una vez.

- **Entidad bancaria (actor externo):** Sistema externo al casino que valida el pago con tarjeta de crédito/débito y el saldo disponible del cliente al comprar fichas. No forma parte de las 12 entidades almacenadas en el modelo del dominio.
