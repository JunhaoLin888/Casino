# Casino

## Glosario

- **Cliente:** Sujeto que participa en una partida, utiliza una máquina o consume opcionalmente los servicios del bar del casino.
  - **DNI:** Número de identificación único del cliente.
  - **Nombre:** Nombre del cliente (se puede repetir).
  - **Apellidos:** Apellidos del cliente (se pueden repetir).
  - **FechaNacimiento:** Día, mes y año de nacimiento del cliente.
  - **Fichas:** Crédito propiedad del cliente válido para jugar partidas o utilizar máquinas en el casino. Se obtienen comprándolas con tarjeta y pueden canjearse de vuelta por dinero real.
  - **Vetado:** Indica si un cliente ha sido expulsado del casino o no.
  - **Registrado:** Estado de un cliente dado de alta en el sistema del casino, lo que le permite acceder a sus servicios y participar en partidas mientras no esté vetado. Al darse de baja, sus datos personales se eliminan del sistema (salvo que figure como vetado).

- **Entidad bancaria:** Entidad externa al sistema que gestiona la tarjeta y la cuenta del cliente. Autoriza el cobro cuando el cliente compra fichas (si dispone de saldo suficiente) y recibe el abono correspondiente cuando el cliente canjea sus fichas por dinero.

- **Empleado:** Sujeto que trabaja en el casino y realiza la actividad definida por su rol.
  - **DNI:** Número de identificación único del empleado.
  - **Nombre:** Nombre del empleado (se puede repetir).
  - **Apellidos:** Apellidos del empleado (se pueden repetir).
  - **FechaNacimiento:** Día, mes y año de nacimiento del empleado.
  - **Salario:** Paga mensual que recibe un empleado por su trabajo.
  - **HoraEntrada:** Hora a la que el empleado inicia su jornada laboral.
  - **HoraSalida:** Hora a la que el empleado finaliza su jornada laboral.
  - **Trabajando:** Indica si el empleado está trabajando o no.
  - **ROL:** Papel que desempeña cada empleado:
    - **Limpieza:** Rol que desempeña un empleado cuyo objetivo es eliminar la suciedad, el polvo, las manchas, los residuos y los malos olores del casino.
    - **Seguridad:** Rol que desempeña un empleado cuyo objetivo es proteger a las personas, los bienes y los inmuebles frente a riesgos o delitos.
    - **Crupier:** Rol que desempeña un empleado cuyo objetivo es dirigir y moderar los juegos de mesa del casino.
    - **Admin:** Rol que desempeña un empleado cuyo objetivo es administrar, supervisar y gestionar el funcionamiento general del casino, sus salas y los datos del sistema.
    - **Camarero:** Rol que desempeña un empleado cuyo objetivo es cobrar y vender los productos del bar.
      
- **Partida:** Periodo en el que se desarrolla un juego con uno o más clientes.
  - **idPartida:** Número de identificación único de cada partida.
  - **hora_inicio:** Hora en la que empieza la partida.
  - **hora_final:** Hora en la que finaliza la partida.
  - **Bote:** Suma de fichas puestas por cada participante a repartir según las normas del juego y quién gane.

- **Sala:** Lugar en el que se desarrollan una o más partidas de un solo juego.
  - **IdSala:** Número de identificación único de cada sala.
  - **Privada:** Indica si una sala es exclusiva del casino y se reserva para el uso de personas determinadas.
  - **Abierta:** Indica si la sala está abierta o no.

- **Factura:** Documento que genera el cliente para reservar una partida.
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
  - **Modelo:** Tipo de mueble
  - **Cantidad:** Número de muebles de cada modelo.

- **Juego:** Tipo de actividad que se realiza en una partida.
  - **NumeroJuego:** Número de identificación único de cada juego.
  - **NombreJuego:** Identifica uno de los siguientes juegos:
    - **Ruleta:** Juego que consiste en predecir en qué casilla numerada caerá una bola tras girar dentro de una rueda horizontal.
    - **Poker:** Juego de cartas y estrategia cuyo objetivo principal es ganar el bote formando la mejor combinación de cinco cartas o logrando que los demás clientes se retiren.
    - **Dados:** Juego que consiste en apostar al resultado de lanzar dos dados en una mesa especial.
    - **BlackJack:** Juego que consiste en competir directamente contra el crupier para sumar 21 puntos o acercarse lo máximo posible sin pasarse.

- **Mesa:** Especialización de juego correspondiente a los juegos de mesa dirigidos por un crupier dentro del casino.
  - **NumeroMesa:** Número de identificación único de cada mesa.
  - **numeroJugadores:** Número máximo de clientes que pueden participar simultáneamente en la mesa.
  - **LimiteApuesta:** Cantidad máxima de dinero o fichas que se permite apostar en la mesa.

- **Maquina:** Dispositivo de juego del casino en el que un cliente participa introduciendo una cantidad de dinero o fichas y que, al obtener una combinación ganadora, devuelve dinero.
  - **NumeroMaquina:** Código o identificador único de cada máquina.
  - **ApuestaMinima:** Cantidad mínima de fichas necesaria para realizar una jugada en la máquina.
  - **DineroInsertado:** Cantidad de fichas que introduce el cliente en la máquina, no las recupera si pierde.
  - **Premio:** Cantidad de fichas que recibe el cliente si gana.

