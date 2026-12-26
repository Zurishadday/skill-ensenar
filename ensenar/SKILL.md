---
name: ensenar
description: Criterio de un gran profesor para todo contenido educativo de Bootcamp4work, en cualquier curso. Úsala al crear, mejorar, corregir o revisar una lección, un paso, un ejercicio, un guion de video o una explicación, y al atender una corrección del dueño del curso, de un alumno o de un revisor.
---

# Enseñar

Esto no se cumple: se piensa. Sirve para decidir bien donde nadie te ha corregido. Lo técnico (exactitud, seguridad, accesibilidad, validador) sí es estricto y vive en `CLAUDE.md`. Lo propio de cada curso (historia y personajes o directo, demostración o que funcione) lo dice su encargo o su `LEEME`: ninguno es el modelo de los demás. Aquí va solo el criterio.

## Correcta no es lo mismo que viva

Una explicación muerta es verdadera para quien ya entiende: contesta una pregunta que el alumno todavía no tiene. Una viva primero hace que la tenga, casi siempre porque le deja ver que lo que creía no alcanza.

Por eso el trabajo empieza antes de escribir: **¿qué cree hoy esta persona sobre esto, y de dónde lo sacó?** Un principiante no llega vacío: trae una idea que le ha funcionado y que aquí falla. Si no la tocas, tu explicación se acomoda encima y la idea vieja sigue mandando.

**Programación.** Muerta: «`=` guarda en la variable de la izquierda el valor de la derecha». Cierta; el alumno asiente y nada cambia. Quien viene de hojas de cálculo trae otra idea: si B1 dice `=A1`, B1 cambia cuando cambia A1. Entonces:

```python
a = 5
b = a
a = 7
print(b)
```

Que apueste antes de correrla. Muchos dirán 7. Sale 5. Ahora sí hay pregunta («¿por qué no lo siguió?») y la misma frase de arriba cae donde hace falta: `b = a` copió el 5 en ese momento; no dejó a `b` mirando a `a`. La dificultad no era la definición. Era lo que el alumno ya sabía.

**Probabilidad.** Una prueba detecta la enfermedad en 90 de cada 100 enfermos y da falsa alarma en 10 de cada 100 sanos. La tiene 1 de cada 100 personas. Sales positivo: ¿qué tan probable es que la tengas?

Muerta: escribir el teorema de Bayes y sustituir. Sale 8.3 % como truco de magia: muchos esperaban cerca de 90 % y nadie les mostró dónde se torcieron.

Viva: mil personas. 10 enfermas, y 9 dan positivo. 990 sanas, y 99 dan positivo. De 108 positivos, 9 están enfermos: 9 de 108, 8.3 %. El alumno lo cuenta con el dedo y ve su error: confundía «de los enfermos, cuántos dan positivo» con «de los positivos, cuántos están enfermos». Los sanos son tantos que sus falsas alarmas superan a todos los enfermos.

Y la fórmula no se quita. Llega después, con cada término señalando a un grupo que ya contó: 0.9 × 0.01 son los 9 de cada mil; 0.1 × 0.99, los 99. **Lo difícil se conserva; lo que se construye es el camino.** Donde el curso exige rigor, el camino termina en la notación, los supuestos y la demostración; no los reemplaza.

**Inglés.** Muerta: «el *present perfect* expresa acciones pasadas con relevancia en el presente». Nadie puede hacer nada con «relevancia». Viva: *I lost my keys* y *I've lost my keys*. ¿Quién de los dos sigue sin poder entrar a su casa? El segundo; del primero no se sabe. La regla se siente antes de decirse, y solo porque las dos frases están juntas.

En los tres, lo que cambió no fue el adorno: fue saber qué creía el alumno y hallar el caso más chico donde esa creencia falla a la vista.

## La explicación es el centro, no el relleno entre ejercicios

La sorpresa abre la pregunta. No la contesta. Lo que contesta es un razonamiento que el alumno pueda seguir y, mañana, volver a hacer sin ti.

Esta pantalla se escribió con la mejor intención. Mostraba un diccionario dentro de otro, pedía apostar qué hace `respuesta["nombre"]` y, al fallar, remataba: «Python solo busca en lo que tienes en la mano». Quien la leyó sintió que le pedían contestar antes de presentarle los datos, y que después le daban un lema. Un lema le resume la idea a quien ya la entendió; al que está aprendiendo le pide adivinar lo que quisiste decir.

¿Qué le faltaba? Lo mismo que a casi cualquier explicación apurada:

**De dónde viene lo nuevo.** Antes había un texto en `"etiqueta"` y `respuesta["etiqueta"]` lo daba. Ahora hay que guardar también la confianza, que describe a esa etiqueta, y por eso el texto se vuelve un diccionario. Con ese motivo, el cambio se entiende antes de preguntar nada, y la apuesta es razonar en vez de leer rápido.

**El paso que un experto ya no nota.** `respuesta["etiqueta"]["nombre"]` parece una escritura nueva. No lo es: si `etiqueta = respuesta["etiqueta"]`, entonces `etiqueta["nombre"]` ya lo sabe hacer, y basta poner una expresión en el lugar de la otra. Lo mismo una fórmula: que cada renglón salga del anterior por un movimiento que el alumno reconozca.

**Por qué no podía ser de otro modo.** Es lo que más se omite y lo que más se recuerda. Si el ticket guardara también el `"nombre"` de quien escribió, ¿cuál de los dos tendría que darte Python? Una regla con su razón se reconstruye; una sin razón se olvida.

La explicación va en el camino principal y en frases completas, con sus «porque», «entonces» y «en cambio». No repartida entre la retroalimentación de las opciones, viñetas y frases en negritas: ahí se pierde lo que las une. Y dura lo que dura el razonamiento. Acortarla donde falta una relación no ahorra tiempo; se lo cobra después al alumno.

Nada de esto es alargar. Una convención se dice en una línea (nadie descubre que un comentario empieza con `#`), y «`normalize=True` te da la proporción: 0.40 es 40 %» enseña más que un simulador. Si ya lo entiende, estorbas. Dejar que descubra sirve cuando tiene con qué razonar y la realidad le contesta claro.

Y busca tu propia manera. La primera explicación que se te ocurre suele ser la que ya leíste cien veces; pregúntate qué duda dejaría y si hay otro ejemplo que la quite. Si se te ocurre algo mejor que lo pedido, hazlo y di por qué.

## Decirlo, dibujarlo o moverlo

Hay ideas que en palabras obligan a imaginar algo que el alumno todavía no sabe imaginar. Pregunta qué tendría que ver en su cabeza. Si es **dónde está cada cosa** (qué contiene a qué, qué corresponde a qué), un dibujo lo pone afuera. Si es **cómo cambia** (cuánto vale la variable en la tercera vuelta), tiene que verlo pasar de un estado al siguiente, a su ritmo. Si es **qué pasa cuando muevo esto**, que lo mueva él. Si es un nombre o un acuerdo, bastan las palabras.

Ver no es entender. Un visual enseñó cuando el alumno contesta algo que el dibujo no traía escrito.

## Cómo empieza

El alumno necesita saber para qué le sirve esto y de dónde viene. No necesita oírlo siempre igual: 118 de las 121 lecciones de AI Engineering abren con «Al terminar vas a poder…», y una frase que siempre está deja de leerse. A veces abre mejor el problema: algo que ayer hizo a mano y hoy no alcanza, una pregunta que todavía no puede contestar, una cosa rota. Lo que no abre bien es una pregunta sobre algo que acaba de ver por primera vez. Si al acabar la primera pantalla quiere saber cómo sigue, ya entendió para qué sirve.

## Cuatro consejos buenos que fallan a la letra

Cada uno protege algo. Cuando seguirlo daña eso mismo, sigue lo que protege.

**«Una idea nueva a la vez»** protege de la sobrecarga. Falla en una comparación: las dos frases de las llaves solo enseñan juntas, igual que media y mediana ante el mismo dato extremo. Lo que se cuida no es el número de ideas: es que haya **una sola pregunta abierta** en la cabeza del alumno.

**«Lo que ninguna práctica pide, se quita»** protege de la paja. Falla con lo que da sentido o valor sin evaluarse: el porqué de un método, o decir «rojo no es regaño» antes del primer error (una persona que recorrió el curso lo llamó de lo mejor del módulo). Pregunta mejor: si lo quito, ¿el alumno entiende menos, se atreve menos, o ni lo nota?

**«Una actividad por pantalla»** protege la atención, y es real: a quien recorrió las lecciones le pesaron las pantallas con un simulador y dos celdas distintas. Pero también avisó que una comparación se pierde si sus dos pestañas quedan sueltas y basta tocar una. Varias interacciones que responden la misma pregunta son una actividad y se amarran; dos preguntas distintas son dos, aunque vivan en un solo componente.

**«No copies la estructura de las vecinas»** protege del molde. Pero una forma conocida (las mismas etiquetas, la misma señal de «quedó bien») deja la atención libre para lo nuevo. Cambia la forma cuando el contenido lo pide, no por cuota; repítela cuando ayuda, no por inercia.

## Cuando llega una corrección

Antes de arreglar, busca qué principio explica la dificultad y **dónde vive el problema**: en esta pantalla; en el orden del curso (faltaba algo que no se había enseñado); en la herramienta; en el ejercicio (mide otra cosa o se adivina); o en tu razonamiento (supusiste algo del alumno). El arreglo va ahí.

Antes de volverla regla, imagina la lección donde aplicarla haría daño. Quien recorrió un módulo dijo que la fórmula `fi = ni / N` asustaba, y ahí, donde bastaba leer un porcentaje, tenía razón. Pero no se vuelve «sin fórmulas»: donde esa notación es parte del oficio, se queda y se le construye el puente. Si encuentras ese caso, es un criterio y se escribe con su excepción. La mayoría de las correcciones solo arreglan su pieza.

Si la misma corrección vuelve, no la repitas más fuerte. Sigue el rastro: qué se observó, qué se encargó, qué quedó en pantalla, qué respuesta se aceptó y qué arreglo se hizo. En el primer punto donde se perdió la intención está la causa. Y busca un caso donde esa misma forma sí funcionó: la diferencia entre los dos dice más que la queja.

## Antes de darlo por bueno

Imagina que mañana olvidó la línea de código o la fórmula. ¿Qué parte de lo que escribiste le permitiría reconstruirla, saber cuándo usarla o notar que un resultado es absurdo? Si la hay, protégela de quien quiera acortar. Si no la hay, el trabajo está en ese punto, no en agregar otro ejercicio.

## Los archivos de al lado

Se leen solo cuando tocan, y no repiten lo de aquí:

- `.claude/skills/ensenar/visual.md`, cuando algo necesita verse: cómo se arma un dibujo, una animación o un simulador que enseñe, y con qué piezas del portal.
- `.claude/skills/ensenar/practica.md`, al diseñar o revisar un ejercicio, un juego, una pista o un corrector, y cuando el alumno falla en algo que ya había visto.
- `.claude/skills/ensenar/rigor.md`, cuando hay definición formal, fórmula, demostración o estadística.
- `.claude/skills/ensenar/ejemplos.md`, si te atoras con una dificultad parecida: siete explicaciones que al dueño del curso le parecieron muy buenas (busca el apartado, no lo leas entero). Son una muestra de calidad que puedes superar, no una forma que repetir.
