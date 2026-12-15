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
