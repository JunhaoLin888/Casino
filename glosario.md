# Casino

## Glosario

- **Cliente:** Sujeto que participa en una partida, utiliza una máquina o consume opcionalmente los servicios del bar del casino.
  - **DNI:** Número de identificación único del cliente.
  - **Nombre:** Nombre del cliente (se puede repetir).
  - **Apellidos:** Apellidos del cliente (se pueden repetir).
  - **FechaNacimiento:** Día, mes y año de nacimiento del cliente.
  - **Fichas:** Crédito válido para jugar partidas en cualquier juego del casino. Las fichas se obtienen pagando dinero real con la tarjeta de crédito/débito de cada cliente.
  - **Vetado:** Indica si un cliente ha sido expulsado del casino o no.
  - **DineroTarjeta:** Dinero disponible en la tarjeta de crédito/débito del cliente. Si el saldo es insuficiente, el cliente no podrá comprar fichas.
  - **Registrado:** Estado de un cliente dado de alta en el sistema del casino, lo que le permite acceder a sus servicios y participar en partidas mientras no esté vetado. Al darse de baja, sus datos personales se eliminan del sistema (salvo que figure como vetado).

- **Empleado:** Sujeto que trabaja en el casino y realiza la actividad definida por su rol.
  - **DNI:** Número de identificación único del empleado.
  - **Nombre:** Nombre del empleado (se puede repetir).
  - **Apellidos:** Apellidos del empleado (se pueden repetir).
  - **FechaNacimiento:** Día, mes y año de nacimiento del empleado.
  - **ROL:** Papel que desempeña cada empleado:
    - **Limpieza:** Rol que desempeña un empleado cuyo objetivo es eliminar la suciedad, el polvo, las manchas, los residuos y los malos olores del casino.
    - **Seguridad:** Rol que desempeña un empleado cuyo objetivo es proteger a las personas, los bienes y los inmuebles frente a riesgos o delitos.
    - **Crupier:** Rol que desempeña un empleado cuyo objetivo es dirigir y moderar los juegos de mesa del casino.
    - **Admin:** Rol que desempeña un empleado cuyo objetivo es administrar, supervisar y gestionar el funcionamiento general del casino, sus salas y los datos del sistema.
    - **Camarero:** Rol que desempeña un empleado cuyo objetivo es atender el bar, vender productos y cobrar las consumiciones.
  - **Salario:** Paga mensual que recibe un empleado por su trabajo.

- **Partida:** Periodo en el que se desarrolla un juego en una mesa concreta con uno o más clientes.
  - **idPartida:** Número de identificación único de cada partida.
  - **hora_inicio:** Hora en la que empieza la partida.
  - **hora_final:** Hora en la que finaliza la partida.

- **Sala:** Lugar del casino destinado a un único juego, en el que se ubican sus mesas o máquinas y se desarrollan las partidas correspondientes.
  - **IdSala:** Número de identificación único de cada sala.
  - **Privada:** Indica si una sala es exclusiva del casino y se reserva para el uso de personas determinadas.
  - **Abierta:** Indica si la sala está abierta o no.

- **Factura:** Documento que genera el cliente para reservar una partida o registrar consumiciones del bar.
  - **NumeroFactura:** Número de identificación único de cada factura.
  - **Importe:** Monto total de dinero gastado en la factura.

- **Bar:** Zona del casino donde se consumen bebidas alcohólicas y otros productos.
  - **Abierto:** Indica si el bar está abierto o no.
  - **DineroDisponible:** Cantidad de dinero con la que cuenta el bar para gestionar sus operaciones y la reposición de productos.

- **Producto:** Bebida o artículo disponible para su venta y consumo en el bar del casino.
  - **IdProducto:** Número o código de identificación único de cada producto.
  - **Nombre:** Nombre de la bebida o producto.
  - **PrecioCompra:** Coste unitario al que el casino adquiere el producto para su inventario.
  - **PrecioVenta:** Precio unitario al que se vende el producto a los clientes en el bar.
  - **Stock:** Cantidad de unidades disponibles de ese producto en el bar.

- **Mobiliario:** Muebles y equipamiento del casino.
  - **Modelo:** Tipo de mueble.
  - **Cantidad:** Número de muebles de cada modelo.

- **Juego:** Catálogo de tipos de actividad de juego que ofrece el casino, ya sea en mesa o en máquina.
  - **NumeroJuego:** Número de identificación único de cada juego.
  - **NombreJuego:** Identifica uno de los siguientes juegos:
    - **Ruleta:** Juego que consiste en predecir en qué casilla numerada caerá una bola tras girar dentro de una rueda horizontal.
    - **Poker:** Juego de cartas y estrategia cuyo objetivo principal es ganar el bote formando la mejor combinación de cinco cartas o logrando que los demás clientes se retiren.
    - **Dados:** Juego que consiste en apostar al resultado de lanzar dos dados en una mesa especial.
    - **BlackJack:** Juego que consiste en competir directamente contra el crupier para sumar 21 puntos o acercarse lo máximo posible sin pasarse.
    - **Tragaperras:** Juego de azar en máquina en el que el cliente apuesta fichas o dinero para girar carretes y obtener premio al alinear combinaciones ganadoras.

- **Mesa:** Estación física de juego ubicada en una sala, asociada a un juego de mesa concreto y dirigida por un crupier dentro del casino.
  - **NumeroMesa:** Número de identificación único de cada mesa.
  - **numeroJugadores:** Número máximo de clientes que pueden participar simultáneamente en la mesa; determina las plazas disponibles para reservar en una partida.
  - **LimiteApuesta:** Cantidad máxima de dinero o fichas que se permite apostar en la mesa.

- **Maquina:** Dispositivo físico de juego ubicado en una sala y asociado a un juego del casino
  - **NumeroMaquina:** Código o identificador único de cada máquina.
  - **ApuestaMinima:** Cantidad mínima de dinero o fichas necesaria para realizar una jugada en la máquina.
  - **LimiteApuesta:** Cantidad máxima de dinero o fichas que se permite apostar en la máquina.

- **Apuesta:** Registro de las fichas que un cliente apuesta en una partida de mesa y del premio que obtiene, cuyo importe anota el crupier cuando la jugada termina fuera del sistema.
  - **idApuesta:** Código o identificador único de cada apuesta. 
  - **importe:** Cantidad de fichas apostadas por el cliente; debe ser mayor que 0 y no superar el LimiteApuesta de la mesa de la partida.
  - **premio:** Cantidad de fichas obtenidas como ganancia en la apuesta; no puede ser negativo y vale 0 mientras no se haya pagado. 
  - **premioPagado:** Indica si el premio de la apuesta ya ha sido abonado al cliente, evitando que pueda pagarse más de una vez. 
