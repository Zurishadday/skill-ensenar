# Practicar y no olvidar

Para un ejercicio, un juego, una pista o un corrector, y para cuando el alumno falla en algo que ya había visto.

## Que pida la decisión que se enseñó

Una lección tenía este objetivo: «Elegir el promedio y no la suma para comparar grupos de distinto tamaño». Sus celdas ya traían escrito `.sum()` en una y `.mean()` en la otra. El alumno corrió las dos, todo salió bien, y nunca eligió nada.

Para que elija hacen falta dos cosas. Una pregunta que diga con precisión qué se quiere saber, sin nombrar el método: «si mañana llega una llamada de cada categoría, ¿cuál esperas que gaste más tokens?». Y datos donde los dos caminos **no coincidan**: «envíos» con 6 llamadas de 50 tokens y «pagos» con 2 de 120. La suma dice envíos (300 contra 240); el promedio, pagos (120 contra 50). Si los dos dan el mismo ganador, el ejercicio no distingue a quien entendió de quien adivinó.

De ahí sale la prueba de cualquier práctica: **intenta ganarla sin entender.** Copia el ejemplo cambiando un nombre. Elige la opción más larga. Aprieta todas. Mueve el control hasta que se ponga verde. Lee el título, la pista o la celda anterior por si ya lo dicen. Si algo de eso funciona, se está midiendo otra cosa.

Si la celda todavía revela la decisión, es **práctica guiada**: la decisión se comprueba en otro lugar.

## El corrector y las pistas

Prueba el corrector con tres respuestas: la esperada, **otra válida** (comillas simples, otro camino al mismo número) y **un error plausible**, el de quien copió sin entender. Si rechaza una respuesta buena, enseña que programar es adivinar lo que quiere la máquina. Y si acepta dos como iguales, que lo sean con los datos de la tarea: en `[2, vacío, 4]`, `.mean()` da 3 y `.sum()/len()` da 2, porque dividen entre cosas distintas.

Una pista apunta a la causa, no a la respuesta: «¿la tabla que agrupas todavía tiene las filas que querías quitar?», no «falta filtrar antes». Suben poco a poco y dejan reintentar sin perder lo hecho.

## Cuánta ayuda

Dónde va cada práctica lo dice «La lección completa y sus partes», en `SKILL.md`: con ayuda dentro de cada parte y sin ella en el último reto. La forma de esa ayuda se elige según lo que se practica: cambiarle algo a uno resuelto, completar un hueco, escribirlo con una pista. Quien ya puede, no está obligado a usarla. Cuida el primer encuentro de **dos cosas conocidas que se combinan**: saber cada una no prepara para juntarlas. La unión se muestra una vez, en la explicación, y después se pide.

## Un juego

Es una práctica con reglas, y aprender reglas cuesta. Vale cuando lo que se decide dentro es justo lo que se enseña, y nunca es más difícil que el concepto. Antes de jugar, el alumno sabe para qué es, qué hacer y cómo sabrá que terminó; la primera vez, la regla se muestra con un caso resuelto. Una práctica sobria que hace pensar vale más que una vistosa que se gana apretando. Su revisión: `docs/juegos-lista.md`.

## Que vuelva cuando hace falta

Lo que se aprendió en el módulo 1 y no se usa hasta el 6 ya no está. Lo importante regresa antes, con otra forma, y a veces sin anunciar qué técnica toca: reconocer cuál usar también se practica. Y haber visto algo no es saberlo: solo se construye sobre lo que hizo solo.

Cuando el alumno falla en algo viejo, averigua cuál de estas es antes de repetir la explicación:

- **Lo olvidó.** Basta un recordatorio: «como el `for` de la 1.3». Si con eso basta, no hay nada que volver a enseñar.
- **Sabe qué quiere y no cómo se escribe.** Es sintaxis: se le deja la forma a la vista.
- **Nunca lo entendió.** La misma explicación no funcionará la segunda vez: hace falta otra entrada, otro ejemplo u otro dibujo.
- **El contexto es nuevo.** Lo sabía allá y no lo reconoce acá. Falta el puente: en qué se parece esto a aquello.

Prueba lo más barato primero.

**Fallar varias veces en lo mismo ya es un dato.** Un resumen con las respuestas correctas no lo repara: las lee y sigue. Señala qué parte conviene mirar otra vez, resuelve uno frente a él y dale otro equivalente **con datos nuevos**, sin cerrarle el paso. Quien acertó no necesita verlo. Y el portal no dice que domina algo quien solo llegó al final (`<CazaElError>` acepta ese repaso adentro).

**La ayuda junto a la duda** devuelve una cosa: una cuenta, un significado, de dónde salió un número. Se abre con el dedo o el teclado, su título es la pregunta que él se haría y no borra lo que llevaba. No va ahí nada que el camino necesite, ni la solución de lo que está por responder. Si todas las pantallas la traen, ya nadie la ve.
