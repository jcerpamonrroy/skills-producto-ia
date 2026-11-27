# Product Delivery Framework

## La Gran Visión del Delivery Pragmático
Un proceso excelente de delivery no se mide por tu Velocity o por cuántos puntos de historia quemaste. Se mide por una sola cosa: ¿Cambiamos la vida de nuestro usuario para bien y logramos un impacto para el negocio? Para lograr eso, necesitamos minimizar el Output (escribir menos código) y maximizar el Outcome (resolver el problema real).

## Etapa 1: Descubrimiento (No construyas el producto equivocado)
Antes de siquiera pensar en bases de datos o interfaces, el equipo entero tiene que entender el "Por Qué" y el "Quién". Si saltas este paso, serás muy eficiente construyendo algo que a nadie le importa.

El Objetivo: Crear Entendimiento Compartido sobre el problema.
Tus Herramientas Clave:
- Opportunity Canvas: Para discutir la idea, mapear el problema actual, y definir claramente los User Outcomes (qué comportamiento del usuario va a cambiar) y los Business Outcomes (cómo ganamos dinero o ahorramos costos).
- Perfiles de Comportamiento / Mapas de Empatía (Empathy Maps): Para ponerle rostro, nombre y contexto a la persona que va a sufrir o amar tu producto. Olvídate de la demografía; enfócate en sus dolores y su entorno.

Paso 1: El Filtro de "Ideas Geniales" (Opportunity Canvas)
Reúne a la tríada (Producto, Diseño, Ingeniería). Dibuja el Canvas en la pared.
Las Preguntas Difíciles:
- El Problema: "¿Qué problema estamos resolviendo?"
- Alternativas actuales: "Si el problema es tan grave, ¿cómo lo están resolviendo hoy sin nosotros?"
- User Outcomes (Resultados del Usuario): "Si hacemos esto maravillosamente bien, ¿qué comportamiento de nuestro usuario cambiará?"
- Business Outcomes: "Si el usuario logra eso, ¿cómo ganamos nosotros?"

Paso 2: Ponerle Cara al Problema (Mapas de Empatía)
Justo al lado de tu Opportunity Canvas, dibuja a tu persona.
Ponle un nombre descriptivo. "Fernando, el chofer de reparto que siempre tiene prisa".
Mapea su contexto: ¿Qué dice?, ¿Qué hace?, ¿Qué siente?
El contexto dicta el diseño.

Paso 3: El Baño de Realidad (Separar Hechos de Suposiciones)
Marquen con una "S" gigante todos los post-its que sean Suposiciones (cosas que creemos que son ciertas pero no hemos comprobado) y con una "H" los Hechos (cosas que sabemos por datos reales o entrevistas).

Paso 4: Validar Rápido (Build to Learn)
Tu misión es convertir las "S" (Suposiciones) en "H" (Hechos) gastando la menor cantidad de dinero y tiempo posible. Usa Entrevistas, Prototipos de Papel, Mockups en Figma, pruebas de "Mago de Oz".

## Etapa 2: El Panorama Completo (User Story Mapping)
Si pasas directamente de la idea a un backlog tradicional, el equipo no sabrá qué está construyendo.
El Objetivo: Ver el elefante completo. Visualizar el viaje del usuario de principio a fin.
El Mindset: Las historias se cuentan, no solo se escriben. Usamos la técnica de las 3 C (Card, Conversation, Confirmation).

Fase 1: Preparar el Escenario (El Encuadre)
Reúne a las personas correctas: (Producto, Diseño, Ingeniería).
Ten a la mano a tus Personas: Perfil de Comportamiento o el Mapa de Empatía.
Define el "Por Qué": ¿Cuál es el problema que estamos resolviendo?

Fase 2: Construir la Columna Vertebral (El "Backbone")
Trazamos la narrativa de izquierda a derecha. Es el flujo de tiempo del usuario.
- Actividades del Usuario (User Activities): Los grandes objetivos (arriba del mapa).
- Pasos del Usuario (User Tasks): Debajo de cada Actividad, desglosa los pasos específicos.
Usa verbos y lenguaje de usuario, no jerga técnica.

Fase 3: Explorar el Cuerpo (Añadir los detalles)
Nos movemos de arriba hacia abajo. El equipo empieza a hacer preguntas (Conversación de las 3 C!).
Lluvia de variaciones y detalles: ¿Qué alternativas hay? ¿Qué pasa si algo sale mal?

## Etapa 3: Slicing (Cortar el Elefante)
Encontrar la versión más pequeña posible de tu producto que entregue valor o nos permita aprender algo. El Slicing es tu arma secreta para Minimizar el Output y Maximizar el Outcome. Es el arte de decir "No, por ahora".

1. Bautiza tu Rebanada (Enfócate en el Outcome, no en las Features)
Cada rebanada (Release o hito) necesita un objetivo claro y medible.

2. La Caminata de Izquierda a Derecha (El Filtro)
Traza una línea horizontal debajo de tu Backbone. Camina a lo largo del mapa, de izquierda a derecha. "Para lograr nuestro objetivo (el Outcome), ¿es ESTO absolutamente necesario?". Si no, bájalo.

3. Encuentra tu "Walking Skeleton" (El Esqueleto Caminante)
Tu primera rebanada, la que queda en la parte superior del mapa, debe formar tu Walking Skeleton. Es la versión más cruda de tu sistema que conecta el viaje del usuario de principio a fin. Funciona, pero apenas.

4. Crea las siguientes Rebanadas (Iteración, no Incremento)
Rebanada 2: Mejoras de usabilidad, automatización, Happy Path ampliado.
Rebanada 3: Casos extremos, optimización, funcionalidades "delightful".

## Etapa 4: Delivery Pragmático (Construcción y Medición)
Aquí es donde abrimos Jira o Trello y los desarrolladores empiezan a escribir código.
El Objetivo: Escribir software sin perder el alma del producto ni el contexto del usuario.

Paso 1: Del Mapa al Tablero (El Puente Peligroso)
No metas todo el mapa a Jira.
El Mapa es tu brújula: Se queda en la pared como tu visión a largo plazo.
El Sprint Backlog es tu linterna: A Jira solo entra la rebanada en la que estamos trabajando ahora.

Paso 2: Las 3 C's en la Línea de Ensamblaje
- Card (La Tarjeta): El ticket en Jira es un recordatorio para conversar.
- Conversation (La Conversación): Antes de programar, el Desarrollador, el QA y el PM discuten durante 5 minutos.
- Confirmation (La Confirmación): Se establecen los Criterios de Aceptación.

Paso 3: Estimación Pragmática (Basta de dogmas)
Tamaño, no tiempo: Usa las estimaciones solo para responder: "¿Es esto lo suficientemente pequeño para terminarlo en unos pocos días?".
Si es muy grande, córtalo.
El riesgo importa más que el tiempo de tecleo.

Paso 4: Construir para Ganar (Build to Earn) y Medir
Calidad no negociable: El código debe ser limpio y escalable.
El "Done" no es el final: Un ticket está terminado cuando medimos el impacto.
Revisa el Outcome: Semanas después del lanzamiento, revisa los datos: "¿Logramos cambiar el comportamiento del usuario?". Si no, el código no sirvió.

Herramientas y Recomendaciones:
- Limitar el Trabajo en Progreso (WIP): Termina las cosas antes de empezar nuevas.
- El "Showcase" (Demostración) sobre los Reportes: Muestra el producto real a los stakeholders.
- Retrospectivas orientadas al cliente: "¿Qué aprendimos de nuestro usuario en este sprint?".