# Auditoría de reglas por autojuego — Operation Overlord digital

## Método
- Autojuego IA vs IA (3 niveles, escenarios Neptune, Cobra, Paris y Campaña, con/sin Estrategia, con/sin Suministro, 2 y 3 jugadores) con un **auditor independiente** (`audit/audit.js`) que envuelve el motor y comprueba, tras cada acción, cada frase del reglamento v1.2 que se puede verificar mecánicamente.
- **Fuzz**: un porcentaje de las respuestas de la IA se sustituye por una respuesta legal aleatoria (10–50 %) para forzar situaciones que la IA nunca elegiría.
- **Oráculo de combate**: el valor de combate de cada ataque se recalcula por separado (unidades, estado, Apoyos, sector, infantería defensora, Puntos Estratégicos, Muralla, Fortificación, cartas) y se compara con el del motor.
- Volumen: ~900 partidas en la primera pasada y otras ~380 tras las últimas correcciones (lotes de 50–60 partidas en los tres niveles, fuzz 0–40 %), **0 violaciones y 0 caídas en la pasada final**.
- **Extensión (`audit/audit_ext.js`)**: oráculos independientes para suministro y refuerzos, que recalculan por su cuenta (a) el estado de suministro de cada unidad (11.2.1, con su propia búsqueda de carreteras), (b) los PS que gana cada bando en la Fase de Suministro (7.3.1: Creully 3, Colleville 2, Bayeux 1, Sainte-Mère 1, Cherbourg 3, Le Havre 3, depósitos, Mulberry, +3 alemanes por Caja libre) y (c) dónde entra cada refuerzo (7.4: Sectores Iniciales, Cajas bloqueadas, playas/puertos, unidades debidas que no desaparecen).

## Fallos del motor encontrados y corregidos (esta auditoría)
1. Divisiones sin hueco en el Orden de Batalla (asignación voraz que ocupaba «IA» antes que el hueco específico).
2. El evento Reemplazo perdía el vínculo con el Cuerpo.
3. Sector marítimo de Granville mal nombrado y sin conexión con Granville.
4. Bonus de Punto Estratégico anulado en todo el ataque si una de las rutas era Fortificación alemana (ahora se calcula por ruta).
5. Reconocimiento reducía también el Puente Destruido (el que da el bonus es el de la ruta ganadora).
6. Atacantes retirándose hacia el sector atacado; defensor sin obligación de activar al menos una División.
7. Diferencias entre lo planificado y lo ejecutado (el tablero cambia entre ataques de una misma activación): caminos, orígenes y destinos se revalidan al ejecutar (incluye sector Boxed, enemigos nuevos, capacidad, origen ocupado por el enemigo en contraataque/ruptura).
8. PS de depósito cobrados dos veces; unidades destruidas que seguían moviéndose; unidades Agotadas que atacaban o se recogían para atacar.
9. Capacidad: un Cuerpo no puede dejar más de 2 Divisiones al marcharse (retirada, conquista, activación); Divisiones de otra nacionalidad en un OdB; recogidas (pickups) que rompían capacidad.
10. Una unidad destruida o ya presente (Utah Bis, 79th ID) volvía a entrar por el calendario de refuerzos.
11. Falsos positivos del auditor corregidos (Ranville, estados transitorios de la Doctrina 7. Armee, divisiones libres durante el combate).

### Segunda pasada (suministro, refuerzos, operaciones, datos de imagen)
12. **11.2.2 Sin suministro**: una unidad con el marcador Unsupplied pasaba a Out Of Supply al final de la activación aunque no se hubiera movido ni combatido; ahora solo si se mueve o lucha (como atacante, defensora o reforzando).
13. **Datos de tablero** (comprobados con la imagen del tablero por reconocimiento de plantillas y color): el Sector gris «START_E» estaba marcado como estación de tren y no lo es (solo START_N1, N4, E2, E4, B, S1 y S3); afectaba a qué Cajas de refuerzo cuentan como bloqueadas y a los trenes.
14. **Depósitos**: 2 PS por Depósito (2.1.5); en Cobra no hay depósito en Cherbourg y en Camino a París no hay en Cherbourg, Saint-Lô ni Caen.
15. **Tarjetas de operaciones**: contrastadas las 45 (21 estratégicas y 24 especiales) con las imágenes: sector, PV, beneficio de inteligencia y mes. Un error: *Sabotage* 5/24 solo es de junio (el motor la ofrecía también en julio).
16. **7.2 Inteligencia (campaña)**: una Operación Estratégica cancelada por espionaje puede planificarse de nuevo el mes siguiente si SHAEF no controla el objetivo; el motor no la volvía a ofrecer nunca.
17. **Capacidad en ataques**: al revalidar el camino de un ataque (otro combate de la activación cambió el tablero) podía cambiar el Sector de partida sin volver a comprobar su capacidad, y acababan 3 Divisiones en un Sector Secundario; ahora se vuelve a comprobar, contando las Divisiones recogidas que viajan con la atacante.
18. Bonificación de Plan: cuenta cada Operación con éxito una sola vez.

### Tercera pasada (semillas nuevas 41000–50000)
19. **Retirada a un sector con enemigo**: una División SHAEF podía retirarse a un sector marítimo ocupado por una División alemana de evento (319. ID en Granville); ahora ningún destino de retirada con unidades enemigas.
20. **Ataque a un sector ya propio**: un segundo ataque de la misma activación sobre un sector recién conquistado metía una 3.ª División (8.3.10); ahora ese ataque no se realiza.
21. **Contraataque con unidades destruidas**: una División destruida en el propio combate seguía en la lista de contraatacantes y se movía muerta; ahora se descartan.
- Pasada final: ~600 partidas adicionales en total desde la primera auditoría de esta fase, 0 violaciones en las últimas 8 tandas.

## Mapa de cobertura
| Bloque | Estado |
|---|---|
| 2 Capacidad y apilamiento, 2.7 Boxed | Comprobado dinámicamente |
| 3.1–3.5 Cuerpos, OdB, estados, agotamiento | Comprobado dinámicamente |
| 5 Puntos de Victoria | Comprobado (cada fuente de PV con valor) |
| 6.2 Festung / 8.3.6 Muralla | Comprobado (combates y cancelación) |
| 7.3.2 mejoras de estado, depósitos | Comprobado |
| 8.2 movimiento (3 sectores, carretera, puentes, tren) | Comprobado en cada camino ejecutado |
| 8.3.1–8.3.12 combate completo | Comprobado + oráculo de valor de combate |
| 9 fin de semana / fin de partida | Comprobado parcialmente |
| 7.3.1 PS ganados (cada fase de suministro) | **Comprobado dinámicamente** (oráculo independiente) |
| 11.2.1 estado de suministro (Unsupplied / Out Of Supply, descarte de depósito) | **Comprobado dinámicamente** (~2.500 unidades-fase abastecidas, ~230 cortadas por pasada) |
| 7.4 Refuerzos (SHAEF y alemanes: lugar de entrada, Cajas bloqueadas, arrastre) | **Comprobado dinámicamente** (excluidas las unidades que entran por carta de evento: 319. ID, 16. SS-D, Replacement) |
| 7.2 Inteligencia (espías, prueba, revelado, cancelación, Fortitude) | Contrastado frase a frase con el código; **sin oráculo dinámico** (depende del azar de la prueba) |
| 9.1 Resolución de operaciones y 24 Operaciones Especiales | Datos contrastados con las 45 tarjetas; efectos revisados a mano uno a uno; sin oráculo dinámico |
| 11.1 tres jugadores, 11.3 estáticas | Activadas en parte de las partidas del auditor |

## Límites (importante)
- Todo se basa en la versión **inglesa 1.2** del reglamento y en las notas de cartas del mod. No he tenido el reglamento en español de agosto de 2026: si difiere, hay que contrastarlo.
- **Datos de imagen**: verificados con el tablero (símbolos de Puntos Estratégicos por plantillas, tipo de sector por color, estaciones y depósitos). Una máquina no los puede validar con autojuego; el método reduce el riesgo pero no lo elimina.
- El texto de algunas Operaciones Especiales (p. ej. «Utah Bis») no está en el reglamento; sigue la carta del mod.
- **Partidas guardadas antiguas**: ahora llevan sello de versión de reglas. Si la partida es de una versión anterior, la app avisa al cargarla (con opción de borrarla); como se reconstruyen repitiendo tus decisiones con las reglas nuevas, puede no desarrollarse igual, y si las decisiones dejan de encajar se detiene la reproducción en ese punto y se continúa jugando. No hay forma de garantizar que una partida antigua se reproduzca idéntica.
- **Tests de interfaz**: los cinco que agotaron el tiempo eran fallos de los propios tests, no del juego: t6 (el botón 👁 ahora está dentro del menú 🧰 y cambió de título), t6/t8/t10 (el tutorial guiado interceptaba los clics), t10 (esperaba la ventana de dados en modo espectador, donde no se muestra a propósito) y t7/t7b (partida online por WebRTC: tardan ~2,5 min, más que el límite anterior). Actualizados y pasan todos, con las dos pantallas online coincidiendo en resultado.

## 22. Auditoría «100 % exacto» — cuarta pasada (14-dic-2026)

**Método**: oráculo independiente ampliado + pruebas de mutación (romper una regla a propósito y comprobar que el oráculo salta).

### Fallos reales encontrados y corregidos en el motor
1. **11.2.2 – marcador Sin Suministro**: la marca «se ha movido» duraba toda la semana; una unidad Unsupplied pasaba a Out Of Supply en una activación en la que ni se movía ni combatía. Ahora «movido» es por activación.
2. **2.1 – capacidad con Cuerpos recogidos**: al atacar, la comprobación de capacidad del sector de origen ignoraba al Cuerpo recogido por el camino; podían acabar dos Cuerpos (VII C + XXX C) en ISIGNY. Corregido.
3. **8.2 – caminos obsoletos**: un ataque/movimiento planificado se ejecutaba con un camino calculado antes de que la unidad cambiara de sitio en la misma activación (la unidad «teletransportada» cruzaba un sector enemigo). Ahora el camino se revalida siempre.

### Oráculos nuevos
- 11.2.2 (cuándo pasa a Out Of Supply; nunca vuelve a Unsupplied), depósitos (2 SP, existencia por escenario, nunca crecen), trenes 7.4.2 (≤3 estaciones con 1 División / ≤2 con 2, estación origen/destino, ruta ferroviaria libre de enemigo/estaciones destruidas, +1 sector después), y comprobación estática de datos de las 45 tarjetas de operación contra la transcripción (`data_check.js`: meses, PV, inteligencia, objetivo → 45/45 coinciden).

### Pruebas de mutación (regla rota a propósito)
Detectadas: capacidad ≤3, Bayeux +2 SP, Sin Suministro que nunca se quita, penalización defensa OOS −1, flip a OOS siempre, depósitos de 3 SP, depósito de Cherbourg en Cobra, PV por destruir unidad 1, PV por objetivo 3/1, límite tras tren, tarjeta Sabotage en julio (vía `data_check.js`).
No detectadas (limitaciones honestas): retirada hacia sector marino enemigo (evento 319. ID, 0 casos en 250 partidas; la invariante 8.2 de bandos mezclados la cubriría si ocurre) y la salvaguarda duplicada de rendición en `retreatDests` (mutante equivalente: la rendición ya se aplica antes).

### Resultados
≈ 700 partidas más (easy/medium/hard, fuzz 0,2–0,4, semillas 62000–73000) tras los arreglos: 0 violaciones, 0 caídas. Tests de interfaz (smoke, OTAN, t5, t9, t11) sin errores de consola. `RULES_REV` = 9 (las partidas guardadas anteriores muestran aviso).

### Reglas aún sin oráculo dinámico
Ninguna de las fases de operaciones: 7.2 y 9.1 tienen ya oráculo propio (ver §23). Los efectos de todas las especiales (2, 3, 4, 5/11, 8/15, 9, 13, 17, 18 y 24) tienen ya comprobación (ver §24).

## 23. Oráculos de 7.2 (inteligencia) y 9.1 (resolución de operaciones)

Se recomputan con la transcripción de las tarjetas (`ops_notes.txt`), no con las tablas del motor.
- **7.2**: nº de cartas reveladas ≤ éxitos del Test (🔍); PV del alemán = suma de «Successful Intel Benefits» (Fortitude y descartes: 0); estratégica revelada → Canceladas; especial revelada → retirada; Fortitude conservada; espía adicional = 2 PV del alemán.
- **9.1**: cada estratégica pendiente se resuelve según el control del objetivo (éxito: SHAEF +PV y ranura de Logradas; fallo: alemán +PV y ranura de Fallidas); especiales 1, 10, 16, 18, 19 y 23 con su condición recalculada; Fortitude no revelada +1 SHAEF; semana vacía al terminar.
- Resultado: ~400 partidas más (easy/medium/hard, fuzz 0,2–0,3): 0 violaciones. Durante la puesta a punto, 4 falsos positivos del oráculo corregidos (espía en semana posterior, nombres «(FICTIONAL)» / «1/1», alias de sector, tren de Cuerpo con 3 Divisiones permitido por la regla).
- **Mutaciones detectadas**: PV de inteligencia +1, PV de fallo −1, estratégica revelada sin cancelar, espía extra a 1 PV.
- **Mutaciones no detectadas** (límite honesto): condiciones de Goodwood (Troarn) y Bluecoat (Mortain): esas cartas se resuelven muy pocas veces en las partidas de la IA (0 casos en 150); y «control ≠ alemán» en lugar de «control = SHAEF» (mutante equivalente: un objetivo siempre es de uno u otro). Recomendable un test dirigido con tablero forzado si se quiere cerrar.

## 24. Efectos de las especiales + test dirigido (14-dic-2026)

**Fallo real corregido – Operación «Britany» (17)**: el Cuerpo se retiraba del tablero pero **nunca volvía** (la lista de regresos no se leía en ningún sitio). Ahora, en la Fase de Refuerzos de 2 semanas después, el Cuerpo regresa con las Divisiones de su Orden de Batalla a un sector objetivo controlado por SHAEF a elección del jugador (popup «Britany: … elige un sector objetivo»; la IA lo decide con su cabeza aprendida de desembarcos). Si no hay sector libre, vuelve la semana siguiente.

**Oráculo en partida (efectos)**: Deadstick y Stack (el alemán pierde 2 SP si puede), Big Ears (+2 PV y −1 SP), Bombardeo alfombra (una División empeora un paso, nunca se destruye), Corentin (cartas = Divisiones al norte, deterioros ≤ bombas, ninguna dos veces), Britany (sale, vuelve en +2 semanas, a objetivo SHAEF con su OdB), Pocket (cerco completo destruye todo en Falaise; incompleto, nada), To the Seine (+1 con Piron/Princess Irene), Sabotaje (marcador con duración «semana siguiente», un puente o una estación).

**Test dirigido con tablero forzado** (`build/test/ops_directed.js`, 31 comprobaciones): Goodwood (cada uno de sus 3 sectores), Bluecoat (con y sin unidad en Mortain), To the Seine (sin bonus, con Piron, con 1 ciudad), Britany (1 y 2 Divisiones, salida, regreso a +2 semanas y no antes, a un objetivo SHAEF, con su OdB), Pocket (completo/incompleto), Deadstick (5→3 SP, 1→0), Stack (con y sin Caen), Utah Bis, Big Ears (con y sin SP).
Mutaciones sobre este test: Goodwood con 2 sectores, Bluecoat siempre, Pocket sin condición, Stack sin condición, Britany que no registra el regreso / no recoloca Divisiones / vuelve 1 semana antes → todas detectadas.

**Resultado**: 150 partidas más (3 niveles, fuzz 0,3): 0 violaciones. `RULES_REV` = 10.

## 25. Quinta pasada frase a frase (v3.6): cartas de evento

Método: comparación carta a carta de las 86 cartas de evento (transcripción `cards_notes.txt` + hoja de cartas alemanas leída de la imagen) contra `events.js` y `combat.js`.

**Fallos reales corregidos (5):**
1. Carta 57 *Bombing*: no se retiraba del juego tras usarse (casilla «Remove after»).
2. *Heroes of Normandie*: «4th» también afectaba a la 4th AD; ahora solo a la 4th ID.
3. *Coup de Bluff*: la exclusión de sectores Objetivo usaba un campo inexistente (`.type`) y nunca se aplicaba.
4. *Regroup*: el destino se validaba con `.type` (inexistente) y la carta nunca funcionaba; ahora exige sector Mayor, no controlado por el rival, a ≤2 sectores.
5. *Attentat at the Wolfsschanze* (carta 41): la bandera se activaba pero nunca se aplicaba al combate. Ahora, toda la semana: el alemán que ataca +1 ATK; que defiende +1 DEF y el atacante −1 (flecha roja).

**Verificación:** `data_check` 86/86 tarjetas coinciden (coste, alternativa, retirada); `events_directed.js` 9/9 (mutaciones de Regroup y Attentat detectadas); `ops_directed.js` 31/31; auditoría IA vs IA ~170 partidas adicionales (fácil/media/difícil, fuzz 0.2–0.4): 0 violaciones, 0 caídas; selfplay difícil OK; tests de interfaz sin errores de consola. RULES_REV = 11.

**(Los límites de esta sección se cerraron en la §26.)**


## 26. Sexta pasada (v3.7): efectos restantes de eventos, OdB, Festungen, 3 jugadores, estáticas

Se leyeron las cartas directamente de las imágenes (hojas de eventos) y se compararon con el motor.

**Fallos reales corregidos (6):**
1. **Tighten Up! (21, 22, 73, 74)** no hacía nada (la bandera se activaba y nunca se leía). Ahora UN Cuerpo del bando que la juega puede terminar en un Sector Secundario tras mover, retirarse/replegarse o conquistarlo; solo ese Cuerpo, solo durante esa semana; puede atacar desde allí.
2. **Erwin Rommel (44)** no hacía nada: ahora los refuerzos alemanes no pueden usar el tren esa semana.
3. **To The Death (47, 48)**: la carta bloqueaba la retirada del *defensor* sin importar el bando (si SHAEF defendía, bloqueaba las retiradas de SHAEF) y no afectaba a los atacantes alemanes; además solo se podía jugar atacando. Ahora afecta a las Divisiones alemanas (ataquen o defiendan; no a los Cuerpos) en retirada y repliegue, y SHAEF puede jugarla en cualquier combate.
4. **Efficient Tactic (28, 29, 58, 59)**: si un bando la jugaba, el otro ya no podía jugar la suya; ahora cada carta fuerza una asignación y pueden jugarse varias.
5. **Air Ban (80–82)**: no se respetaba «no más de 2 marcadores» (la carta se pagaba y se perdía).
6. **11.1 tres jugadores**: faltaba el intercambio de cartas de Evento 1 por 1 entre los dos jugadores SHAEF («no pueden regalarse»). Implementado al comienzo de cada semana (la regla dice «en cualquier momento»; se modela un punto fijo por semana, con ventana para el humano y decisión aprendida para la IA).
Además, **Regroup (27, 75, 76)**: «2 Sectors away» se interpreta ahora como distancia **exactamente 2** (el reglamento escribe «1 or 2 Sectors» cuando quiere un rango, y «a Major Sector situated 2 Sectors away» para la distancia exacta).

**Verificado sin cambios:** Faster! (+2 sectores, solo al bando que la juega, sin bono si ataca), Storm/Mulberry (−2 PS, se restablece), Wunderwaffen (−2 PS), Resistance (desplaza una llegada una semana), Flak 88 (devuelve al Blindado a su sector y no se activa), Headswapping (5 Divisiones activadas), 3.2 huecos del OdB por símbolo (nuevo oráculo dinámico, ~200 000 comprobaciones/lote, 0 violaciones), nacionalidades, Cuerpo solo en Sector Mayor (con excepción Tighten Up!), Festungen (fichas por mes, −2, PV semanal y final, retirada al conquistar), 11.3 estáticas (1 PS al mover; 0 en OdB o recién llegadas; sin PS no se mueven; retirada de 1 sector).

**Pruebas:** `events_directed.js` 40/40 (mutaciones de To the Death, Rommel, Tighten Up!, Air Ban, Regroup detectadas); `ops_directed` 31/31; `data_check` 45+86; ~250 partidas IA vs IA nuevas (fácil/media/difícil, fuzz 0.3): 0 violaciones, 0 caídas; Tighten Up! ejercitada 25 veces por lote. RULES_REV = 12.

**Límites que persisten:** el intercambio de cartas «en cualquier momento» se ofrece una vez por semana; la cláusula «o una estación de tren más» de la carta Faster! de SHAEF (77/78) no tiene efecto porque SHAEF no usa trenes (reglamento 2.1.2/7.4.2); el descarte de Festungen al cambiar de mes (con PV de «fin de mes») se apoya en el glosario, no en el texto de 6.2, que el PDF entrega ilegible.

## 27. Séptima pasada (v3.8)

**Fallos reales corregidos**
- Orden de doctrinas (8.3.1, pasos 9-10): ahora elige primero el atacante y después el defensor (antes al revés).
- Corps sin divisiones que se retiran: ahora pueden terminar en Sector menor si está activo Tighten Up!.
- Bonificación de plan (6.1 y 10): solo puntúa con 2 o más Operaciones del mismo Plan completadas (+1 PV por cada una), lo que coincide con los dos textos del reglamento. Se verificó que la lectura alternativa («1 lograda de 2 planificadas») contradice 6.1.

**Revisado sin cambios**
- Secuencia de combate 8.3.1 pasos 1-8, mazos de combate, reset y retirada de Shaken (7.1), PV de fin de partida, Festungen finales, divisiones agotadas, doctrinas (15A / US 1 / BR 2 / PZW).
- Planificación 6.1: 4 a 6 Operaciones Estratégicas (6 a 8 en Paris), máximo 2 Estratégicas por semana y Especiales sin límite semanal, de acuerdo con las reglas.

**Comprobaciones**: ops_directed 31/31, events_directed 44/44, data_check 45 tarjetas y 86 eventos sin discrepancias, auditoría 100 partidas (fácil y difícil, con fuzz 0.3) sin violaciones ni caídas, autoaprendizaje difícil 4 partidas correctas, pruebas de interfaz sin errores de consola.

**Sin verificar con oráculo dinámico**: etiquetas de victoria específicas por escenario, límite de gasto de PV, compra de espías (7.2) y recompra de apoyos (7.3.2), y el rango de doctrina (interpretado como 0 a 2 sectores).

## 28. Octava pasada (v3.9): verificación de lo que quedaba pendiente

**Fallos reales corregidos (todos de 11.2.2, División Sin Suministro)**
- Un Cuerpo que se mueve más de 1 Sector arrastraba a sus Divisiones Sin Suministro en la Orden de Batalla; ahora se desprende de ellas (3.2: «puede desprender cualquiera de sus Divisiones»).
- Una División Sin Suministro podía reforzar un ataque (reforzar es atacar), ser recogida y atacar con el grupo, o ser recogida a más de 1 Sector; ahora no.
- Replegarse (retirada voluntaria) y Ruptura/Contraataque de una División Sin Suministro eran de 2 Sectores (o 2 para blindadas); ahora 1.
- Etiquetas de victoria: SHAEF usa «Victoria histórica» (10-14) y «Victoria mayor» (15+); Alemania «mayor» (10-14) y «total» (15+), según las tablas de cada escenario.

**Verificado sin cambios (con test dirigido nuevo supply_intel_directed.js, 29 comprobaciones y mutaciones detectadas)**
7.2 Inteligencia (1 espía gratis, 2 PV por adicional, 1 carta SHAEF por espía, PV de la carta revelada, descarte y Fortitude); 7.3.2 mejora de estado (2 SP infantería, 3 SP blindada, un paso por fase); 7.3.3 movilizar apoyos (1 SP); 7.4.2 refuerzos adicionales (test de 3 bombas una sola vez, 1 PV por División, Fortitude gratis); 5 límite de gasto de PV (casilla de 15, confirmado en la imagen del reglamento) y fin de partida a 15 al final de la semana; depósitos y preparación de escenarios; planificación 6.1 (máx. 2 estratégicas por semana, rangos 4-6 / 6-8).

**Interpretaciones que se mantienen**: rango de doctrina 0-2 Sectores (el cuerpo defensor en el propio sector cuenta); la División de Fortitude exige haber superado el test de Alto Mando (glosario: «una sola prueba superada»).

**Comprobaciones**: auditoría 3 semillas × 3 niveles × 40 partidas sin violaciones; ops 31/31, eventos 44/44, suministro 29/29, data_check sin discrepancias; interfaz sin errores.

## 29. Novena pasada (v4.0)

**Fallos reales corregidos**
- 2.3 Zonas de Lanzamiento: el combate de una Zona ocupada por el enemigo se cancelaba siempre (el motor veía su propia División como «sector ya ocupado»). Ahora se resuelve, sin Apoyos para ninguno de los dos bandos y sin retirada de las Divisiones SHAEF a un Sector Marítimo; solo las otras Divisiones aerotransportadas americanas pueden reforzar el ataque. En los escenarios entregados no hay alemanes en las Zonas al empezar, por lo que no se manifestaba.
- 2.4.1 / 2.1.1: un refuerzo alemán colocado en un Sector Objetivo con marcador de control SHAEF no retiraba el marcador (ni daba los 2 PV de reconquista); al marcharse, el sector seguía contando como SHAEF.
- 11.2.2 (de la pasada anterior, ya incluida): Sin Suministro no ataca, no se mueve más de 1 Sector, ni arrastrado por su Cuerpo.

**Método nuevo**: barrido de mutaciones automático sobre líneas con referencia a reglas (30 mutantes): los supervivientes eran equivalentes o estaban en comentarios; permitió detectar la falta de oráculo del control de objetivos (añadido) y revisar 2.3.

**Oráculos nuevos**: control de Sectores Objetivo tras cada activación; Sin Suministro (ataque, refuerzo, movimiento). Un oráculo de Divisiones Agotadas se retiró por dar falsos positivos (el motor ya filtra esas unidades antes de combatir).

**Comprobaciones**: ops 31/31, eventos 44/44, suministro/inteligencia/zonas/control 35/35, data_check sin discrepancias, auditoría 6 tandas × 30 partidas sin violaciones, interfaz sin errores.

**Sin verificar con oráculo dinámico**: 7.4.4 (traslado de Cuerpos entre Ejércitos), puentes destruidos (probado solo con tests de operaciones), Muralla del Atlántico 8.3.6 frente a texto garbled del PDF, y las interpretaciones ya indicadas.

## 30. Décima pasada («Verifica todo», sin cambios de reglas)
- **7.4.4 Traslado de Cuerpos** (página 18 del reglamento, leída en imagen): solo se trasladan cuerpos con el parche impreso en dos tableros (EE. UU. VIII y XV; británico I); las divisiones, sus marcadores de estado y los apoyos de su Orden de Batalla viajan con el cuerpo, y solo ocurre en la fase de refuerzos. El motor lo cumple; nuevo test dirigido (supply_intel_directed: 40/40).
- **8.3.6 Muralla Atlántica** (página 21, leída en imagen): ataque desde el mar a un Sector de Playa sin Divisiones alemanas, división ficticia VC 0, 8 o más de daño para conquistar, marcador de Cabeza de playa/Mulberry y anulación de la Fortificación al vencer. El motor lo cumple. Interpretación mantenida: un Cuerpo solo en el Sector cuenta como «sin Divisiones» (se retira por 8.3.3 y queda el Sector vacío).
- Tests: ops 31/31, events 44/44, supply_intel 40/40. Auditorías (15 partidas × 3 niveles × 4 escenarios, fuzz 0.3, semilla 98410): 0 violaciones, 0 caídas.
- **Sin verificar aún**: puentes destruidos (solo por tests de ops), detalles de escenario más allá de depósitos/PS, e interpretaciones mantenidas (doctrina 0–2 Sectores, Fortitude con tirada de Alto Mando). No se afirma exactitud del 100 %.

## 31. Undécima pasada («Verifica todo»: puentes, hojas de escenario, glosario)
**Fallos reales corregidos (3):**
1. **Puentes destruidos / Sabotaje (carta: «se descarta al final de la semana siguiente»)**: el marcador duraba una semana de más (se retiraba en la resolución de la segunda semana posterior). Ahora se descarta al final de la semana siguiente a su colocación. Test dirigido con mutación detectada. Además se mantiene la retirada mensual de marcadores rotos («Preparar el mes», campaña).
2. **Hoja de Neptune (12.1)**: «el primer turno (6 de junio) las Divisiones aerotransportadas no pueden entrar en Sectores Objetivo controlados por el enemigo» no estaba implementado. Ahora: no pueden moverse ni atacar hacia ellos, no refuerzan ataques hacia ellos, no acompañan a un Cuerpo ni a una División que entre/ataque, y el Cuerpo no las arrastra al avanzar tras vencer. Oráculo nuevo (12.1) en el momento del movimiento; mutación detectada (49 violaciones en 28 partidas sin la regla); 0 con ella.
3. **Erratas de la hoja de Cobra**: Rouen = LXXXI K + FLAK + Artillerie (sin StuG Bde); La Haye-du-Puits = 2. PzD + 91. ID (Agotada) y la 243. ID en Villers-Bocage (el motor tenía 2. PzD y 243. ID intercambiadas). Caen/Thury-Harcourt/Gold/Carpiquet ya coincidían.
4. **Cobra: traslado del I Cuerpo británico al 1.er Ejército canadiense en la 3.ª semana de julio** es obligatorio por la hoja; antes se preguntaba. Ahora se aplica y se anuncia con ventana.

**Verificado sin cambios:** 8.2.5 (cruce solo desde adyacente y sin continuar, +3 de defensa, el tren no cruza), valores de Puntos Estratégicos (2.5), 7.4.4, 8.3.6, hoja de París (marcadores SHAEF en Cherbourg y La Haye, depósitos, 8 PV de dificultad, 2 fases de suministro/activación, iniciativa alemana en la 2.ª, retirada de Agotadas en Sector inicial), hojas Neptune/Cobra (3 PS, depósitos, 4 rondas, 1–2/1–3 Sectores, sin Ruptura/Contraataque el primer turno, LXXXI AK 2 PV, Le Havre/Dieppe 1 PV), glosario (PV por División/Cuerpo destruido, Agotadas enemigas al final, Festung semanal y final).
**Pruebas:** ops 31/31, events 44/44, supply_intel 49/49, data_check 0 discrepancias, selfplay OK, auditorías 24 partidas × 3 niveles (neptune+campaña) y 20 × 3 niveles (4 escenarios) con 0 violaciones tras las correcciones, UI smoke/tnato/t5/t9/t11 sin errores. RULES_REV = 16.
**Sin verificar aún:** la hoja gráfica original de Cobra solo se conoce por el extracto del mod más las erratas (el resto de sectores se da por bueno); las interpretaciones mantenidas (doctrina 0–2 Sectores, Fortitude con tirada de Alto Mando, sin adicionales en junio sin eventos). No se afirma exactitud del 100 %.

## 32. Duodécima pasada: hojas originales de Cobra leídas en imagen
Leí las dos hojas del mod (alemana 826D0F7C6F y SHAEF 4F98D9C004) y la errata de ambas versiones del reglamento (junio y noviembre) y las comparé con el motor sector por sector.
- **Coinciden:** Périers, Saint-Lô, Caen (errata), Coulevain, Moult, Rouen (errata), Caumont, Les Moutiers, Villers-Bocage, Falaise, Cinthéaux, La Haye (errata), Graignes, St-Jean-de-Daye, Troarn, Cabourg, Le Havre, Dieppe, Starts, reservas de los tres Ejércitos alemanes y todos los refuerzos alemanes; todos los sectores SHAEF (incluido Gold/Carpiquet de la errata), reservas y refuerzos de julio (la errata sitúa II C.C, 4th AD, 1st Canadian A., Bde Piron y Royal Art en la semana 3, como el motor).
- **Corregido 1 — «ASSIGN: SHA / EXH»:** la hoja deja al dueño elegir qué División recibe cada marcador; el motor lo asignaba siempre a la primera. Ahora el jugador humano elige con una ventana al empezar (SHA impreso bajo la 101st en Sainte-Mère-Église no se elige) y la IA usa el reparto por defecto. Cubre Cobra y París. Test dirigido.
- **Corregido 2 — apoyos con X:** en Cobra y París (alemanes) «todos los apoyos sin usar, salvo los marcados con X» van a la caja de destruidos; el motor metía también los X (Sturm Flak, Beutepanzer, Tiger…), que podían recomprarse. Ahora quedan fuera del juego. Neptune sigue con «todos». Test dirigido.
- **Duda abierta:** la errata de junio coloca la 1. SS-PzD y la 16. FD en Thury-Harcourt; la de noviembre (más reciente) ya no dibuja esa caja y tampoco dice que se retiren. Mantengo ambas divisiones en Thury-Harcourt.
- Pruebas: ops 31/31, events 44/44, supply_intel 58/58, data_check 0, auditorías 72 partidas (3 niveles × 4 escenarios) 0 violaciones, interfaz sin errores; RULES_REV = 17.
- Sin verificar: la IA no elige los marcadores ASSIGN por autoaprendizaje; hojas de París y Neptune solo por mi transcripción anterior.

## 33. Decimotercera pasada: hojas de Neptune, París y Campaña leídas en imagen + tres interpretaciones
Leí en imagen todas las hojas del mod (Neptune alemana A35C1C8EC1 y SHAEF 964D4F5CB5; París SHAEF 91BD787EA4 y alemana 6184C83822; Campaña alemana FDA9C7129C; Cobra SHAEF 4F98D9C004 para las semanas de julio/agosto) y las comparé unidad por unidad con el motor (sectores, Cuerpos, Divisiones, apoyos, reservas de Ejército, marcadores SHA/EXH, refuerzos por semana y caja, parejas «sector de inicio distinto», refuerzos adicionales, eventos, Zonas de Lanzamiento).
- **Coincide:** toda la hoja alemana y SHAEF de Neptune, la SHAEF de París, la alemana de Campaña (refuerzos de junio a agosto y adicionales) y la alemana de París salvo lo siguiente.
- **Corregido 1 — Nebelwerf Bde (Neptune y Campaña):** la hoja muestra «II FK + Nebelwerf Bde + 353. ID» en los refuerzos de Bretagne de la 3.ª semana de junio; el motor nunca hacía llegar la Nebelwerf. Ahora llega en JUN3 a la reserva de Ejército (7.4.3).
- **Corregido 2 — «START BRETAGNE» de París:** LXXIV K + FLAK + Artillerie; los dos apoyos estaban en la caja de destruidos. Ahora están en el Orden de Batalla del Cuerpo desde el inicio (12.1). Con ello las 7 Artillerie y las FLAK suman lo que indica la hoja.
- **Corregido 3 — ocupación tras conquistar (8.3.10), hallado por el auditor con semillas nuevas:** el Cuerpo se movía antes que la División obligatoria; si el Cuerpo traía su OdB completo, la División libre entraba igualmente y se superaba la capacidad (Cuerpo + OdB + 1 División libre). Ahora entra primero la División obligatoria y el Cuerpo solo entra si cabe; si no cabe, sus Divisiones elegidas ocupan solas.
- **Interpretaciones revisadas contra el texto:**
  - *Refuerzos adicionales en junio sin cartas de Evento*: no es interpretación; Neptune y Campaña lo dicen literalmente (ambas ediciones).
  - *Regroup «2 Sectors away»*: el motor ya usa distancia exactamente 2 (la misma lectura que el reglamento da a «Major Sector situated 2 Sectors away» en la retirada del Cuerpo); no hay FAQ que lo aclare.
  - *Doctrina 0–2 Sectores*: 3.1.1 dice «1 o 2 Sectores», el glosario «2 Sectores» y la Plana Mayor «solo si uno de los Cuerpos participa»; el motor admite 0–2 (unión de los tres textos: Cuerpo en el Sector atacado, o a 1 o 2).
  - *Fortitude*: la Prueba de Alto Mando autoriza «refuerzos adicionales» en general y Fortitude los trae «gratis» (sin pagar 1 PV); el motor exige la Prueba una vez y luego Fortitude no cuesta PV. El texto no lo dice de forma explícita.
- **Duda de hoja:** la 1. SS-PzD y la 16. FD en Thury-Harcourt (Cobra) siguen como en §32.
- Pruebas: ops 31/31, events 44/44, supply_intel 64/64 (nuevos tests de Nebelwerf y Bretagne; con los datos antiguos fallan 4), data_check 0; auditoría 24 partidas × 3 niveles (semilla 99400, fuzz 0.5), 32 × 2 niveles × 2 semillas (99500, 99600) y 16 × 3 niveles (99300): 0 violaciones tras corregir (antes: 26 casos en la partida paris#99314); interfaz sin errores; RULES_REV = 18.
- Sin verificar: la Campaña SHAEF (semanas de julio/agosto) solo se contrastó con la hoja de Cobra, que no cubre julio W1 ni agosto W1; el mod no trae hoja SHAEF de Campaña. La IA no elige los marcadores ASSIGN por autoaprendizaje. No afirmo exactitud del 100 %.


## 34. v4.4 – Hoja SHAEF de Campaña, Thury-Harcourt y ASSIGN de la IA

- **Hoja SHAEF de Campaña** (0123405124 del mod, antes creída inexistente): comparada semana a semana. Corregidos dos apoyos que sobraban en mi transcripción: Royal Artillery (julio S1, británicos) y Armored Grp (julio S3, EE. UU.). Junio S2/S3 y agosto S1 coinciden con la hoja. Test dirigido nuevo (tabla completa JUN2–AGO1); si se revierte el dato, falla.
- **Canadienses de julio S2/S3 en Campaña**: la hoja muestra la versión previa a la errata (II C.C., 2nd C.ID, 4th AD en S2; 1st Canadian A. + Bde Piron + Royal Art en S3). El motor aplica la errata de Cobra (S2: 2nd C.ID + RAF/Armoured Bde/Royal Art; S3: II C.C. + 4th AD + 1st Canadian A. + Bde Piron + Royal Art). Es una **decisión**, no una verificación: la errata va impresa solo bajo Cobra; se aplica a Campaña por el criterio «lo más reciente prevalece». Puede invertirse.
- **Thury-Harcourt (Cobra)**: la hoja original pone 1. SS-PzD y 16. FD en Caen; la errata de junio las mueve a Thury-Harcourt; la de noviembre no dibuja esa caja pero tampoco ordena quitarlas. Se mantienen en Thury-Harcourt (omisión ≠ derogación). Sigue siendo una interpretación.
- **ASSIGN SHA/EXH de la IA**: ahora sale de autoaprendizaje (claves `assignE`/`assignS` por nivel y bando, REINFORCE como el resto de decisiones opcionales). Cerebros reentrenados (30 partidas por nivel).
- RULES_REV 19. Pruebas: ops 31/31, events 44/44, supply_intel 70/70; auditoría independiente 20×easy (Campaña/París, 99700), 20×hard (Cobra/Neptune, 99800), 16×medium (4 escenarios, 99900): 0 violaciones, 0 crashes; pruebas de interfaz sin errores.
- **Sigue sin verificar**: doctrina 0–2 Sectores, Fortitude con la Prueba de Alto Mando, sin refuerzos adicionales en junio sin cartas (las tres interpretaciones), los canadienses de Campaña y Thury-Harcourt de arriba. No afirmo exactitud del 100 %.


## 35. v4.5 – Verificación de las cinco interpretaciones abiertas

Fuentes: reglamento de junio y de noviembre de 2026 (texto y páginas 9, 17, 27–30, 36), hojas del mod, Lua del mod (solo animación de montaje, sin reglas).

1. **Doctrina 0–2 Sectores – se mantiene.** Ambas ediciones dicen igual: 3.1.1 «1 o 2 Sectores de un Cuerpo del Ejército», el glosario «2 Sector away», y la plancha de Ejército «usar en combate solo si uno de los Cuerpos está implicado». El §3.2 define «participar» (0) y «1 o 2 Sectores» para los apoyos. La única lectura que cumple los tres textos es la unión (0–2). Test dirigido nuevo (0, 1 y 2 sí; 3 no).
2. **Fortitude – CAMBIADO.** La carta («descártala para traer una División de una Caja Adicional») y el apartado «Operation Fortitude» no mencionan la Prueba; la Prueba de 7.4.2 condiciona «gastar PV» y el Cuerpo gratuito. Ahora: la División de Fortitude llega gratis, sin Prueba y sin PV; las de pago y el Cuerpo gratuito exigen la Prueba (una sola vez). Una Caja bloqueada sigue sin aportar.
3. **Junio sin cartas de Evento – CAMBIADO.** El texto (ambas ediciones) prohíbe los adicionales en junio «sin la ayuda de cartas de Evento»; las cartas (Y'a Plus Dégun Ici!, A L'Arvoyure!, Degemer Mat!) traen ellas mismas su División. Antes, jugar una de ellas abría además la vía de PV y Fortitude en junio, y el indicador no se reiniciaba. Ahora en junio solo entra la División de la propia carta.
4. **Canadienses de Campaña – CAMBIADO.** La nota de la errata dice «en este escenario» y habla de la última semana de julio de Cobra (julio solo tiene 3 semanas). La hoja de Campaña imprime su propio calendario, así que se sigue literal: JUL2 = II C.C + 2nd C.ID + 4th AD (RAF, Armoured Bde, Royal Art); JUL3 = 1st Canadian A. (Bde Piron, Royal Art). Cobra conserva la errata. Nota: en Campaña el II C.C llega una semana antes que su Ejército (el motor lo deja sin doctrina hasta JUL3).
5. **Thury-Harcourt – se mantiene.** La errata de junio mueve la 1. SS-PzD y la 16. FD de Caen a Thury-Harcourt para dejar sitio a la 12. SS-PzD (que libera Carpiquet para los británicos 49th/53rd); la de noviembre redibuja Caen igual pero omite la caja. Quitarlas sería una rebaja silenciosa no escrita en ningún sitio; se interpreta como omisión del dibujo.
- Nuevo oráculo independiente 7.4.2 en el auditor (junio, Pfrrfrllr, cajas bloqueadas, PV, Prueba, un Cuerpo máximo con División de su Caja, Fortitude restantes); con el cobro de PV anulado salta, con el motor correcto no.
- RULES_REV 20. Tests: ops 31, events 44, supply_intel 74; data_check 45+86 sin discrepancias; auditoría 24×easy (96100), 24×hard (96200, 97200), 24×easy (97100), 18×medium (97300) y tres series de campaña: 0 violaciones, 0 fallos; UI sin errores.
- **Sigue sin verificar**: que la errata de noviembre no pretendiera quitar la 1. SS-PzD y la 16. FD; que el II C.C sin Ejército activo una semana sea lo previsto; las lecturas 1–3 son interpretaciones de texto ambiguo, no confirmadas por un FAQ oficial (no hay FAQ en los archivos). No afirmo exactitud del 100 %.


## 36. v4.6 – Fuentes oficiales nuevas y revisión de §35

Fuentes nuevas halladas en vucasims.com/pages/downloads: **Errata & Clarifications v1.0 (8 abril 2026)** y el **Reglamento en español (11 agosto 2026, PDF de imagen leído por OCR)**. Quedan sin leer: «Rules as published (dic. 2025)» y la «Living rules (junio 2026)» de BGG (la web de BGG no es accesible desde aquí).

- **Fe de erratas de abril 2026** (solo Cobra): 5 StuG Bde pero 4 en la mezcla (el motor ya usa un Panzer KG, ver Cobra) y «la 243.ID está en La Haye y en Villers-Bocage: empieza en La Haye y la 2.PzD en Villers-Bocage». Las erratas posteriores del reglamento (junio, agosto y noviembre) ponen La Haye = 2.PzD + 91.ID (EXH) y la 243.ID en Villers-Bocage, que es lo que usa el motor; se aplica la más reciente. **Sin clarificaciones** sobre Fortitude, adicionales, Doctrina, canadienses ni Thury-Harcourt.
- **Thury-Harcourt – CONFIRMADO mantener.** El reglamento español de agosto de 2026 imprime la caja THURY-HARCOURT (3) con 1. SS-PzD y 16. FD en la errata de Cobra, igual que el de junio; solo la edición de noviembre la omite. Dos de tres documentos oficiales la traen y ninguno ordena quitarlas.
- **Doctrina – CONFIRMADO.** Español: «a 1 o 2 Sectores de distancia de un Cuerpo»; glosario «a 2 Sectores». Mismos textos que el inglés; se mantiene la unión 0–2 con la plancha «Cuerpo implicado».
- **Fortitude – REVERTIDO a exigir la Prueba (corrige §35).** Nuevo argumento: el glosario (inglés y español) dice que los refuerzos adicionales «están sujetos a una única prueba exitosa», la leyenda del icono Bomba dice que «determina el acceso a los refuerzos adicionales», y Fortitude es «gratis» con la misma palabra que el Cuerpo gratuito, que sí exige la Prueba (es coste en PV, no acceso). Ahora: tras la Prueba (una vez), la primera División de Fortitude llega sin PV. Oráculo del auditor actualizado.
- **Junio – CONFIRMADO.** Español: «sin la ayuda de las cartas de Evento», igual. Se mantiene: solo entra la División de la propia carta de Evento.
- **Canadienses en Campaña:** el español no añade nada a Campaña; Cobra español p.27 coincide con la errata aplicada (II C.C, 4th AD y 1.er Ejército canadiense en la semana 3). Se mantiene la hoja de Campaña literal.
- **II C.C sin Ejército activo – resuelto sin inventar reglas:** 3.2 dice «los canadienses están bajo mando británico». Hasta que entra el 1.er Ejército canadiense el II C.C. depende del 2.º Ejército británico y pasa al canadiense al entrar. **Fallo encontrado:** `armyFor` comparaba el nombre «II C. C (Canadian)» con «II C. C», así que el II C.C. nunca pertenecía al Ejército canadiense en ningún escenario; corregido. Tests dirigidos nuevos (3).
- RULES_REV 21. Tests: ops 31, events 44, supply_intel 78; data_check 0 discrepancias; auditoría 24×easy (94100), 24×hard (94200), 20×medium (94300) y las de §35 con el oráculo 7.4.2 de Fortitude: 0 violaciones, 0 fallos; UI sin errores.
- **Sigue sin verificar**: «Rules as published (dic. 2025)» y la «Living rules» de BGG; si la omisión de Thury-Harcourt en noviembre es intencional (no hay texto que lo diga); el reparto de apoyos del Ejército canadiense cuando el II C.C. llega antes; la lectura de Fortitude sigue siendo interpretación de texto ambiguo. No afirmo exactitud del 100 %.


## 37. v4.6 (sin cambios de motor) – Lectura de todas las ediciones oficiales

Descargadas y leídas desde la web oficial de VUCA: **reglamento de diciembre de 2025 (v1.0, «OO_Rulebook_18_DEC_2025»)**, además de la fe de erratas de abril de 2026 y el reglamento español de agosto de 2026 (§36). Junto con las dos ediciones ya auditadas (junio v1.2 y noviembre), **no queda ningún documento oficial publicado sin leer** (la «Living rules» de BGG es la v1.2 de junio, que ya tenía; los hilos del foro de BGG no son accesibles desde aquí y no existen FAQ oficiales).

- **Fortitude – más apoyo textual para exigir la Prueba.** El reglamento de diciembre de 2025, 6.1.3, dice: «más tarde puede descartar esta carta para traer refuerzos (ver 7.4.2 Refuerzos alemanes)». La carta remite a 7.4.2 entero, y 7.4.2 abre con la Prueba de Alto Mando. Con el glosario («disponibilidad sujeta a una única prueba exitosa»), la leyenda del icono Bomba y la palabra «gratis» (que el Cuerpo gratuito también usa y exige la Prueba), cinco indicios apuntan a lo mismo y ninguno al contrario. El motor ya lo hace así.
- **Prueba de Alto Mando:** diciembre decía «1 carta por cada Sector Objetivo *Mayor* conquistado»; junio y noviembre dicen «cada Sector Objetivo». Prevalece lo último (el motor cuenta todos los Objetivos).
- **Doctrina, junio sin Eventos, Thury-Harcourt:** diciembre repite los mismos textos de doctrina («1 o 2 Sectores») y de junio («sin la ayuda de cartas de Evento»); no aporta cambios. Thury-Harcourt no existe aún en diciembre (la errata nace en junio).
- **II C.C antes de su Ejército:** el reglamento (todas las ediciones) solo dice «los canadienses están bajo mando británico»; el motor lo trata como británico hasta que entra el 1.er Ejército canadiense y entonces lo pasa a él, con sus apoyos en el Orden de Batalla (igual que el traslado del I Cuerpo). Ningún texto dice más.
- **Diferencias entre ediciones (diciembre → junio → noviembre)** revisadas en bloque (≈ 220 cambios sustantivos): Festungen boca abajo y reveladas, Zonas de Lanzamiento, Cajas (Boxed) reescritas, un Cuerpo en Festung no está obligado a retirarse, el atacante debe obtener CV ≥ 8 contra un sector solo con Cuerpo, Sainte-Mère-Église opcional, glosario de Control/Depósito. Todo esto ya estaba implementado y auditado en v3.8–v4.5 contra la edición de noviembre.
- **Qué significa «100 %»:** no puedo demostrarlo; sí puedo decir que cada frase de los cinco documentos oficiales se ha contrastado y que lo que queda son **cuatro lecturas de texto ambiguo** (doctrina 0–2, Fortitude con Prueba, junio solo por la propia carta de Evento, omisión de Thury-Harcourt en noviembre), cada una apoyada por más textos que su alternativa. Si VUCA publica una aclaración oficial, se cambian en una línea.


## §38 — Segunda auditoría profunda con un oráculo independiente (v4.7)

**Oráculo 2 (`oracle2.js`)**, escrito aparte de `audit.js`/`audit_ext.js`: no envuelve ninguna función del motor; solo observa el estado público en cada decisión de la IA y lo contrasta con cálculos propios sobre `data.json` en bruto (grafo, tipos de sector, calendario) y sobre el texto del reglamento.
Comprobaciones: L1 libro de PV reconstruido desde el registro (importes 2/2/1, quién puntúa, gastos de PV con sentido); L2 marcador dentro de ±15; L3 conservación de unidades y destruidas que no resucitan; L4 desplazamientos con camino en el grafo; L5 estados 0–2; L6 cada cambio de control de Objetivo tiene su PV; L7 capacidad de Sectores (tipos M/O/S del JSON) y Cuerpo solo en Mayor (salvo Tighten Up!); L8 calendario de refuerzos (cada unidad citada está en juego o consta por qué espera); L9 nivel de victoria recalculado; L10 divisiones agotadas = PV; R1 impactos = ⌊CV rival/4⌋; R2 destinos de retirada (≤2 sectores, no al atacado, no adyacente a enemigo salvo mar —«los Sectores Marítimos se consideran no adyacentes»—, no Objetivo enemigo, estáticas 1 sector); R3 alcance de movimiento y destino de Cuerpos.
Prueba de mutación: impactos +1 (R1), quitar el recorte de PV (L2) y quitar la regla de adyacencia en retiradas (R2) se detectan los tres.

**Fallo real encontrado y corregido:** el marcador de PV no se recortaba en la última casilla. Podía quedar en −17 y, si luego puntuaba el rival dentro de la misma semana, el resultado final difería del de un marcador físico (que no pasa de ±15; los PV sobrantes se pierden). `addVP` ahora recorta a ±15 (regla 5/5.1). `audit.js` ajustado al recorte; test dirigido nuevo (82 comprobaciones en `supply_intel_directed`).
**Mejora menor:** cuando una Caja de refuerzos alemana está bloqueada y no hay caja contigua libre, las unidades esperan y ahora se anuncia con ventana informativa y mensaje (antes era silencioso).

**Resultados:** oráculo 2: 40 partidas difíciles (45.000 decisiones), 24 fáciles, 24 medias, 12 + 8 de contraste: 0 violaciones, 0 caídas. `audit.js` tras el cambio: 24 medias, 20 difíciles, 24 fáciles: 0 violaciones. Tests: ops 31, events 44, supply_intel 82, data_check 45+86, selfplay y 6 pruebas de interfaz sin errores. RULES_REV = 22.

**Sin verificar por el oráculo 2 (sigue sin afirmarse el 100 %):** suministro 11.2 (grafo de carreteras/ferrocarril), valor de combate completo (solo se comprueba el número de impactos, no la suma de bonos), símbolos de destrucción de Apoyo de la pista de daño (solo se verifican contra la transcripción del tablero), efectos de cartas de Evento y las cuatro lecturas ambiguas ya listadas (doctrina 0–2, Fortitude con Prueba, junio sin adicionales, Thury-Harcourt en la errata de noviembre).


## §39 — Verificación completa con el oráculo 2 (v4.8)

Tandas con `oracle2.js` sobre los 4 escenarios y los 3 niveles (fuzz 0,2): 40 fáciles, 40 medias, 40 difíciles (primera tanda); 36 medias + 36 difíciles tras los arreglos; 40 difíciles + 40 medias finales (otras semillas): ≈ 500.000 decisiones observadas, 0 violaciones y 0 caídas en las tandas finales. `audit.js` (48 partidas más) y los tests dirigidos también limpios.

**Fallo real encontrado y corregido:** la carta de Evento 34 «Arrivederci Dolce Italia» colocaba la 16. SS-D en Domfront aunque allí hubiera un Cuerpo con el Orden de Batalla lleno (el Sector quedaba con Cuerpo + División libre, contra 2.1/3.2/8.2.3). Ahora la carta solo es jugable si la División cabe (`capacityOK`). Test dirigido nuevo con mutación comprobada (supply_intel_directed: 84).
**Aclaraciones del oráculo (falsos positivos descartados):** Sectores Marítimos no cuentan como adyacentes (p. 16 del reglamento); un Cuerpo puede quedarse en Secundario por Tighten Up! en semanas posteriores hasta que se active; las Divisiones de un Cuerpo SHAEF sin espacio esperan con él; Resistance retrasa una llegada alemana.
**Mejora de transparencia:** cuando una Caja de refuerzos alemana bloqueada deja unidades esperando, ahora queda registrado qué unidades esperan.
RULES_REV = 23. Sin verificar (igual que §38): suministro 11.2, suma completa de bonos del valor de combate, símbolos de la pista de daño, efectos de Eventos y las cuatro lecturas ambiguas. No afirmo exactitud del 100 %.

## §40 (v4.9) Oráculo independiente ampliado: «verificar todo profundamente»
Sin cambios en el motor (RULES_REV 23). Se amplió `oracle2.js` con:
- **R4** recálculo completo del valor de combate (tabla 8.3.7): CV de unidades, Aturdido −1, Agotado −2, Fuera de Suministro −2, Apoyos por nombre (p.22), Flak 88, penalización de sector (objetivo −3 / mayor −2 / secundario −1 / mar 0), Festung −2, infantería defensora −1 (ART/HOBART), puntos estratégicos (máximo entre aristas paralelas; Fortificación/Muralla solo si ataca SHAEF; puente destruido 3; Reconocimiento −1), cartas contra el mazo 4.2.2, atentado; el residuo se atribuye a doctrina/eventos (doctrina exige Cuerpo de Ejército ≤2 sectores).
- **R6** suministro 11.2 con BFS propio (ocupación/control enemigo, cajas bloqueadas, destinos alemán y SHAEF).
- **R5/R1** pista de daño leída de la imagen del tablero (filas HITS y SUPP, valores 1–32): impactos = floor(v/4) (tope 8), símbolo de destrucción de Apoyo en 3,7,11,15,19,23,26,27,30 y doble en 31; se comprueba que se destruyen al menos tantos Apoyos usados como símbolos.
Resultados: 120 partidas (40 fácil, 40 media, 40 difícil; 4 escenarios; fuzz 0,25), ~144.000 decisiones, 4.921 CV recalculados: 0 violaciones, 0 caídas. Mutaciones detectadas: sanción de objetivo 3→2 (R4), quitar bloqueo por ocupación enemiga (R6), no destruir Apoyos (R5, 49 avisos).
Sigue sin verificar por oráculo: efectos de cartas de evento, valores numéricos de doctrinas, rutas de suministro por cajas con PS de cruce, valores CV de unidades (imágenes de bloques) y las cuatro lecturas ambiguas ya documentadas.

## §41 (v4.10) Oráculo de cartas de Evento (R7) — segunda ampliación de «verificar todo profundamente»
Motor sin cambios (RULES_REV 23). `oracle2.js` incorpora una tabla propia de las 86 cartas (transcrita de `cards_notes.txt`, sin usar `OVL.EVENTS`) y envuelve cada carta jugada comprobando, con el estado antes/después:
- bando propietario, ventana de juego (incluidas las de julio/agosto), coste en PS y PV, retirada del juego;
- usos alternativos (+1 PS / +1 ATK/DEF) permitidos por cada carta;
- bonos de combate (+2/+3 según unidad o nación implicada, solo atacante/defensor según la carta; Rangers/Lovat por el Apoyo);
- efectos: Lost Supply/Captured Supply +2 PS, Jubilant (SP↔PV con tope), Lüttich +3 PV, Feeling Blue, Snipers, Fatal Error, Buried Tigers, Headswapping (5 divisiones alemanas), Coup de Bluff (agotada, no en Objetivo), Repos, Führer's Fury, Arrivederci, Flak 88, Y'R'Pleut, Rommel, Dollmann.
Además L9 reconoce la victoria inmediata de la Operación «Victory» (lectura: «two-star Victory» = Victoria Mayor SHAEF).
Resultados: 6 lotes de 40 partidas (easy/medium/hard, 4 escenarios, fuzz 0,25–0,3), ~16.000 cartas jugadas, 0 violaciones del motor. Falsos positivos del oráculo corregidos: Feeling Blue retira la carta rival (no la propia), Jubilant con el marcador de PV ya en −15, «6th AD» blindada vs «6th Airborne» (Red Devils). Mutaciones detectadas: Lost Supply +1 y «Hidden in the Ruins» +1.
Sin verificar finamente (solo coste/ventana): Regroup, Efficient Tactic, To the Death, Resistance, Bad Weather, Storm, Air Ban, Bombing, Replacement, cartas de Caja adicional, Tighten Up!, Faster!, Initiative, Sicherheitsdienst, Ian Fleming, destrucción de Apoyos por Tiffy/PIATs/Bazookas/Flakvierling (efecto no medido).

## §42 (v4.11) Oráculo ampliado (doctrinas exactas + efectos de eventos) — FALLO REAL CORREGIDO
**Fallo del motor hallado por el oráculo (R7):** las cartas «A L'Arvoyure!» (42), «Y'a Plus Dégun Ici!» (43) y «Degemer Mat!» (7) («Engage a Division from the … Additional Box») se pagaban (2 PS) y se retiraban del juego **sin hacer nada**: en `events.js` había dos definiciones de `P.playEvent` y el caso `addBox` solo estaba en la copia muerta. Se eliminó la copia duplicada y se añadió el caso a la definición viva; si la caja de refuerzo no tiene sitio libre, la División espera en ella con aviso. Test dirigido nuevo (events_directed 47; mutación verificada). RULES_REV 24.
**Oráculo:** (a) valor exacto de las Doctrinas (15. Armee +2 DEF defensa; 1st US +2 ATK ataque; 2nd British +1 por División británica de Infantería; Panzergruppe West +1 por División Acorazada alemana): 281+ usos, 0 fallos, mutación detectada; (b) efectos de Air Ban, Bombing, Replacement, Verlorenes Paradies, Cajas adicionales, Regroup (2 unidades, Sector Mayor, a 2 Sectores, no controlado por el rival), Tighten Up!, Faster!, Attentat, To the Death, Culin, Efficient Tactic y destrucción de Apoyos (Flakvierling, PIATs, Bazookas, Tiffy).
Resultados tras la corrección: oracle2 40 easy/40 medium/40 hard (0 violaciones), audit.js 24 hard 0, ops 31, events 47, supply_intel 84, data_check 45+86 sin discrepancias, selfplay OK, UI sin errores.
Sin verificar finamente: Resistance, Bad Weather, Storm (efectos), Initiative, Sicherheitsdienst, Ian Fleming, valores CV de unidades (imágenes de bloques), rutas de suministro con cajas de cruce de caminos, y las cuatro lecturas ambiguas ya documentadas.

## §43 (v4.11, ampliación) Efectos restantes de eventos en el oráculo
R7 comprueba además Bad Weather (aplaza una División que llega esa semana), Resistance (desplaza una llegada alemana de esa semana), Sicherheitsdienst (Espía gratuito), Ian Fleming (descarta la Operación) y Storm (solo Mulberry existente). 120 partidas (easy/medium/hard), 0 violaciones. Motor sin cambios respecto a §42.
Sigue sin verificar: el sorteo de Storm (cartas robadas), Initiative (se juega fuera de `playEvent`), valores CV de unidades (imágenes de bloques), suministro por cajas de cruce de caminos y las lecturas ambiguas documentadas.

## §44 (v4.12) Valores de unidades, Storm, Initiative y suministro por Cruces de caminos — SEGUNDO FALLO REAL CORREGIDO
**Valores de combate de las 112 unidades:** comprobados contra las texturas de los bloques del mod (cara frontal de cada bloque, 4 hojas de contacto): nombre, CV, tipo (Infantería/Acorazada/Cuerpo) y marcadores rojos de «Estática» (265, 711, 243, 266, 716, 709) coinciden con el motor en las 112 (script `units_check.js`, 0 discrepancias).
**Storm (10/11) e Initiative (25/26):** tests dirigidos con mazo controlado (con Bomba en cualquiera de las 2 cartas → un Mulberry dañado; sin Bomba, ninguno; se roban exactamente 2) y la Iniciativa alemana se activa. events_directed 58.
**Suministro/movimiento por Cruces de caminos (2.7):** el oráculo R6 ahora aplica también la «línea virtual» de los Cruces de caminos boxed. Detectó un **fallo real**: `buildGraph` no registraba como extremos de un punto estratégico los sectores de las aristas que compartían carretera con otra (p. ej. LAIGLE–MORTAGNE con el cruce X12), de modo que el cruce X12 no estaba «boxed» por LAIGLE y MORTAGNE y unidades alemanas cortadas (331. ID, 16. FD, 85. ID, 346. ID en la partida paris#9930) figuraban como abastecidas; el mismo error afectaba al movimiento y a la retirada por esos cruces. Corregido (`spEnds` completo para todos los puntos) + test dirigido (supply_intel 85; mutación: 6 extremos faltantes detectados). RULES_REV 25.
Regresión: oracle2 120 partidas (easy/medium/hard) 0 violaciones; audit.js 24 hard + 24 medium 0; ops 31, events 58, supply_intel 85; data_check 45+86; selfplay OK; UI sin errores.
**Sigue sin verificarse (decisión tuya o fuera de mi alcance):** las cuatro lecturas ambiguas (doctrina 0–2 sectores, Fortitude/Prueba de Alto Mando, junio sin refuerzos adicionales salvo cartas, Thury-Harcourt en la errata de noviembre) y la lectura de «Victory» (two-star = Victoria Mayor). Son decisiones de interpretación del reglamento; ningún oráculo puede resolverlas: necesito tu confirmación.

## §45 Contraste con las Erratas y Aclaraciones oficiales (8 abril 2026, resumen)
Fuente: vucasims.com/pages/downloads → OO_Errata_Clarifications_v1.0_APRIL_8_2026.pdf (leído solo como resumen).
- Cobra: 4 StuG Bde (no 5) → motor: 4. OK. 243. ID en La Haye-du-Puits y 2. PzD en Villers-Bocage → ya corregido (§32).
- Ferrocarril: solo Alemania mueve por tren en Refuerzos (`trainEligible` exige side G). OK.
- Espías: primer espía gratis, cada adicional 2 PV (`ops.js` free=1+freeSpy; spendVP 2). OK.
- Cartas de Operación Estratégica: el mes impreso no restringe (`planOperations` no filtra las estratégicas por mes). OK.
- Objetivos: 2 PV al tomar/retomar (reglamento 2.1.1; la copia de RulesPal dice 1 PV en 2.1.1 y 2 en 5.1 — el PDF oficial dice 2; motor: 2).
- Cartas: 151 reales (no 153); el motor no depende del total.
Pruebas: ops 31, events 58, supply/intel 85 sin fallos; oracle2 12 partidas hard (seed 9950) sin violaciones, solo las notas conocidas.
Sin cerrar (no hay fuente): doctrina 0–2 sectores, Fortitude↔prueba de Alto Mando, «Victory» de dos estrellas, Thury-Harcourt. Pendiente: PDF de erratas original y reglas vivas de BGG.

## §46 Pasada independiente con un segundo texto del reglamento (RulesPal) — 0 discrepancias
Se extrajeron del texto público todos los números y pasos de las secciones 2–9 y escenarios, y se compararon con el motor:
- Mazos de combate (10 cartas: SHAEF 0,1,2,2,3,3,3,4,4,5; Alemán 0,2,2,3,3,3,4,4,5,5) = `ccDef`. Mano de 5 cartas de Evento.
- Penalizaciones de sector −3/−2/−1 (`combat.js` L411); bonos de punto estratégico +1/+2/+3/+4 y Puente Destruido +3 (`spBonusOf`).
- PS iniciales de SHAEF: Creully 3, Colleville 2, Bayeux 1, Sainte-Mère-Église 1, Cherbourg 3, Le Havre 3 (`phases.js` L192); mejora 2 PS Infantería / 3 PS Blindados; movilizar apoyo 1 PS.
- Depósitos con 2 PS en campaña (Cherbourg, Saint-Lô, Caen, Argentan, Le Havre, Dieppe); victoria inicial: fácil SHAEF 0, equilibrado 5, fácil Alemania 10 (Neptune/Cobra) u 8 (resto).
- Ronda 1 de junio: movimiento 1–2 sectores y sin Ruptura/Contraataque; LXXXI AK cuesta 2 PV en su primera activación; opción C de daños (destruir 2 apoyos) solo con ≥2 apoyos; contraataque solo si el atacante abandonó un sector de origen; ≥8 de daño para conquistar sector sin División; ruptura: Infantería 1, Blindados 2.
- Espía: primero gratis, adicional 2 PV; tren: solo alemanes; Operaciones Estratégicas sin restricción de mes.
Resultado: coincide todo. Nota: RulesPal contradice al PDF en 1 PV vs 2 PV por objetivo (el PDF oficial dice 2; motor 2).
Sigue sin fuente: doctrina 0–2 sectores, Fortitude↔Alto Mando, «Victory» de dos estrellas, Thury-Harcourt.

## §47 (v4.13) Relectura del PDF original (reglamento de noviembre 2026) — 4 DISCREPANCIAS REALES CORREGIDAS
Se extrajo el texto del PDF por bloques (limpio, sin columnas mezcladas) y se leyeron las páginas 7–13, 15–29 y 36 comparándolas con el motor. Además se revisaron las imágenes de los recuadros «ERRATA» y «PRECISION» del propio reglamento, que eran más recientes que las transcripciones de las cartas usadas hasta ahora:
1. **15. Armee (tablero, p.15 y errata p.29):** «In Defense: −2 to the opponent's Combat Value». El motor sumaba +2 a la DEFENSA propia (efecto distinto: el daño que sufre un bando depende del valor del RIVAL). Ahora resta 2 al valor del ATACANTE (`computeCV`). Oráculos (oracle2 R4, audit.js) actualizados; mutación (volver a +2 DEF) detectada.
2. **Regroup (cartas 27/75/76), recuadro PRECISION p.11:** «Units may be up to 2 sectors away from the chosen Sector» (antes: exactamente 2) y «cannot be played during the opponent's turn» (antes solo se podía jugar una vez, al inicio de la fase). Ahora se ofrece al comienzo del turno propio de cada activación (ventana `turnStart`, solo el jugador al que le toca) y las unidades pueden estar a 0–2 Sectores del destino.
3. **Rangers lead the way (71) y Lord Lovat (72), ERRATA p.7:** +2 ATK/+2 DEF (antes +1) si activas al menos un Apoyo Commandos **o** Rangers PROPIO (antes: cada carta solo su apoyo, y se miraban los apoyos de ambos bandos).
4. **Operaciones Especiales, ERRATA p.13:** «Allo Adolf» solo en AGOSTO (antes junio) y «Pfrrfrllr» solo en JUNIO (antes agosto).
5. **Escenario París, ERRATA p.29:** reserva del 15. Armee = FLAK + Sturm Flak Rgt (antes FLAK + Artillerie).
Contrastado y sin cambios: hoja de Cobra (errata p.28: Gold, Carpiquet, Rouen, La Haye-du-Puits, Caen y refuerzos de julio), mazos de combate 4.2.2, costes, bonos, ruptura/contraataque, suministro 11.2, tren, estáticas 11.3, Boxed 2.7, resultados 8.3.8, fin de semana 9 y fin de partida 10.
Pruebas v4.13: ops 31, events 67 (nuevos: Regroup 0–2 y turno propio, Rangers/Lovat, meses de Allo Adolf/Pfrrfrllr), supply/intel 85; oracle2 120 partidas (40 easy/40 medium/40 hard, 4 escenarios) 0 violaciones; audit.js 24 hard + 24 medium 0 violaciones; data_check 45+86, units_check 112: 0 discrepancias; selfplay y UI (smoke, t_assign, tnato) sin errores.
Sigue sin fuente: doctrina a 0 sectores (el texto dice «1 o 2»; el glosario «2»), Fortitude↔prueba de Alto Mando, «Victory» de dos estrellas, Thury-Harcourt.
