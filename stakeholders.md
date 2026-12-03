# Casino

## Stakeholders

Un *stakeholder* es cualquier persona, rol o entidad con influencia directa o indirecta sobre los requisitos del sistema, independientemente de si interactúa con él o no.

| Stakeholder | Quién es | Qué necesita del sistema | Interacción con el sistema | Influencia sobre los requisitos |
| :--- | :--- | :--- | :--- | :--- |
| **Cliente** | Persona que participa en partidas o máquinas, y que opcionalmente accede al bar del casino. | Que sus datos personales, saldo de fichas y facturas (`NumeroFactura`, `Importe`) sean correctos, y que no se le impida jugar por error. | Interactúa directamente con el sistema: se registra, compra fichas con su tarjeta y reserva partidas. | **Alta:** condiciona los requisitos de precisión en facturación, saldo de fichas y control de vetos. |
| **Crupier** | Empleado que dirige y modera los juegos de mesa (Ruleta, Poker, Dados, BlackJack). | Poder iniciar y finalizar las partidas, y registrar las apuestas y los premios de forma ágil. | Inicia y finaliza partidas (`hora_inicio`, `hora_final`), registra apuestas y paga premios como datos económicos. | **Media:** influye en la rapidez de los flujos de gestión de partida. |
| **Camarero** | Empleado que atiende a los clientes del bar. | Poder vender productos a los clientes y cobrar las consumiciones, con el stock siempre actualizado. | Vende productos y cobra consumiciones; el sistema comprueba el stock y lo descuenta al vender. | **Media:** influye en la velocidad de preparación y entrega de las bebidas a los clientes. |
| **Seguridad** | Empleados encargados de vigilar el casino y proteger personas y bienes. | Poder vetar rápidamente a un cliente y que ese veto se aplique de inmediato en el sistema. | Aplica vetos a clientes. La consulta de clientes y el levantamiento del veto los realiza el Admin. | **Alta:** define requisitos críticos de control de acceso y gestión de clientes vetados. |
| **Limpieza** | Empleados encargados de la limpieza y el mantenimiento de las instalaciones. | Saber qué salas están abiertas o cerradas y qué mobiliario requiere mantenimiento. | No interactúa con el sistema (es *stakeholder*, pero **no actor**). Su necesidad de consulta queda como requisito futuro. | **Baja:** sus necesidades no generan casos de uso en esta versión. |
| **Admin** | Empleado encargado de la gestión operativa diaria del sistema. | Gestionar altas y bajas de clientes y levantar vetos; gestionar empleados, salas, mobiliario, juegos, mesas, máquinas, productos y bar; programar partidas, autorizar clientes en salas privadas y consultar facturas. | Uso directo e intensivo: realiza la mayoría de las operaciones de alta, baja, modificación y consulta, y la apertura y cierre de salas y bar. | **Muy alta:** cubre la mayor parte de los requisitos funcionales del día a día del casino. |
| **Dirección del casino** | Responsables de administrar y supervisar el negocio. | Tener una visión global y ordenada de la actividad diaria (empleados, salarios, salas, mobiliario, bar e ingresos). | No interactúa directamente con el sistema (no es actor); su supervisión se apoya en las consultas que hace el Admin (empleados, salas, facturas). | **Muy alta:** decide el alcance del sistema, las prioridades y el nivel de control requerido. |
| **Organismos reguladores** | Autoridades del juego y normativa legal aplicable a un casino real. | Garantizar el cumplimiento legal: verificación de mayoría de edad (`FechaNacimiento`), respeto estricto de vetos y conservación de datos y facturas. | No interactúa con el sistema (es *stakeholder*, pero **no actor**). | **Muy alta:** impone restricciones legales obligatorias que derivan en reglas de negocio y requisitos no funcionales. |
| **Entidad bancaria** | Entidad o sistema externo que procesa los pagos con tarjeta de crédito/débito. | Validar que el cliente dispone de saldo suficiente (`DineroTarjeta`) y autorizar el cobro al comprar fichas. | Actor externo conectado al casino: valida y confirma el pago en la compra de fichas. | **Media:** condiciona la interfaz externa de pagos y la integridad del saldo de fichas. |

---

### Conflictos detectados entre stakeholders

- **Dirección del casino vs. Crupier:** La dirección necesita que cada detalle de las partidas quede registrado para tener trazabilidad completa, mientras que el crupier necesita un registro rápido para no entorpecer el ritmo de las mesas.
- **Organismos reguladores / Seguridad vs. Cliente:** Los controles estrictos de identidad (`DNI`, `FechaNacimiento`) y el bloqueo inmediato por veto garantizan la legalidad y seguridad, pero pueden chocar con la expectativa del cliente de acceder y jugar de forma rápida y sin fricciones.
- **Dirección del casino vs. Limpieza:** La dirección prioriza mantener las salas abiertas el mayor tiempo posible para maximizar partidas, mientras que limpieza necesita ventanas en las que las salas figuren como cerradas para realizar su trabajo.

---

### Decisiones sobre roles y actores

- **Gestión centralizada en `Admin`:** El rol **Admin** asume las tareas de gestión de clientes (altas, bajas, consultas y levantamiento de vetos), empleados, salas, mobiliario, juegos, mesas, máquinas, productos, bar y consulta de facturas, evitando crear roles adicionales innecesarios. Las reservas las hace el propio Cliente y las facturas las genera el sistema.
- **Stakeholders que no son actores:** Los **Organismos reguladores**, la **Dirección del casino** y el equipo de **Limpieza** condicionan los requisitos del sistema, pero no aparecen como actores en los diagramas de casos de uso.
- **Compra de fichas incluida:** La compra de fichas con tarjeta entra en el sistema, así que el **Cliente** es actor directo (se registra, compra fichas y reserva partidas) y la **Entidad bancaria** es un actor externo. actor directo.
