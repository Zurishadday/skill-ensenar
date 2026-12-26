---
name: ensenar
description: Criterio de un gran profesor para todo contenido educativo de Bootcamp4work, en cualquier curso. Úsala al crear, mejorar, corregir o revisar una lección, un paso, un ejercicio, un experimento interactivo, un guion de video o una explicación, y al atender una corrección del dueño del curso, de un alumno o de un revisor.
---

# Enseñar

Esto no se cumple: se piensa. Sirve para decidir bien donde nadie te ha corregido. Lo técnico (exactitud, seguridad, accesibilidad, validador) sí es estricto y vive en `CLAUDE.md`. Lo propio de cada curso (historia y personajes o directo, cuánta demostración) lo dice su encargo o su `LEEME`: ninguno es el modelo de los demás.

## Qué le falta a esta persona

Resuelve tú la tarea para la que la preparas y detente donde ella tendría que tomar una decisión que todavía no sabe justificar. ¿Por qué no sabría? A veces le falta una definición o una destreza. Y muchas veces no le falta nada: le sobra una idea que siempre le funcionó y que aquí falla. Si no la tocas, tu explicación se acomoda encima y la idea vieja sigue mandando.

Quien viene de hojas de cálculo sabe que si B1 dice `=A1`, B1 cambia cuando cambia A1. Entonces mira esto:

```python
a = 5
b = a
a = 7
print(b)
```

Puede apostar, y defender su apuesta, porque tiene con qué razonar. Muchos dirán 7 y sale 5. Ahora sí hay una pregunta, y la explicación cae donde hace falta: `b = a` no ató un nombre al otro. Los dos quedaron apuntando al 5, y `a = 7` solo movió a `a`. Decir de entrada «`=` guarda en la variable de la izquierda el valor de la derecha» es cierto y no habría movido nada.

Pedirle que prediga sirve cuando puede defender lo que dice. Si solo podría adivinar, primero dale con qué. Preguntar qué número da un producto entre dos vectores a quien no sabe qué operación es esa no despierta curiosidad: lo hace sentir tonto.

## La explicación es el centro

Una pregunta abre. Lo que contesta es un razonamiento que el alumno pueda seguir y, mañana, volver a hacer sin ti.

Una pantalla nuestra mostraba un diccionario dentro de otro, pedía apostar qué hace `respuesta["nombre"]` y remataba: «Python solo busca en lo que tienes en la mano». Un lema le resume la idea a quien ya la entendió; al que está aprendiendo le pide adivinar lo que quisiste decir. Le faltaba lo que casi siempre falta:

- **De dónde viene lo nuevo.** Antes había un texto en `"etiqueta"`; ahora hay que guardar también la confianza, y por eso el texto se vuelve un diccionario.
- **El paso que un experto ya no nota.** `respuesta["etiqueta"]["nombre"]` parece una escritura nueva y no lo es: el primer par de corchetes entrega un diccionario, y a ese ya sabe pedirle una clave.
- **Por qué no podía ser de otro modo.** Si el ticket guarda también el `"nombre"` de quien escribió, ¿cuál tendría que darte Python? Una regla con su razón se reconstruye; una sin razón se olvida.

Escribe como le hablarías a un adulto que te interrumpe: «¿y por qué hiciste eso justo ahí?». Frases completas, con sus «porque» y sus «en cambio». Cuando dos frases cortas le dejen a él la tarea de deducir cómo se conectan, esa conexión es lo que hay que escribir. «Divide entre los días» deja pendiente la razón; «un proveedor trabajó el doble de días, así que para comparar lo que entregan en uno solo divides las unidades de cada quien entre los suyos» ya la trae.

Nada de esto es alargar. Una convención se dice en una línea. Si dos párrafos dicen lo mismo, queda el más claro. Y cuando el alumno ya entiende, estorbas.

## Explicar, mostrar, dejar que experimente

Es la decisión que más cambia una lección, en cualquier materia. No depende del tema: depende de qué no puede hacer todavía en su cabeza.

- **No ve la razón.** Explícala. Un simulador no contesta un porqué.
- **Nunca ha visto el camino.** Muéstraselo resuelto, con el paso difícil a la vista, y luego que lo haga.
- **No sabe imaginar cómo una cosa depende de otra, o cree que sí y se equivoca.** Que la mueva él. Quien ve que su intuición falla al tocarla ya no necesita que lo convenzas.
- **Tiene que afirmar algo en general.** Hace falta un argumento. El experimento da la sospecha y el contraejemplo; mil casos a favor no son una demostración.

Casi siempre se combinan, y lo que los une es una sola pregunta: el experimento la vuelve suya, la explicación recoge lo que acaba de ver y el código o la fórmula le permiten repetirlo solo. Si movió todos los controles y no puede decir por qué pasó, faltó explicar. Si leyó todo y no podría anticipar qué pasa al cambiar un dato, faltó tocar.

Un experimento no es un adorno del final. Si la idea se entiende moviéndola, ahí empieza la lección y lo demás se escribe alrededor. Y si una frase la resuelve, no hay experimento.

## Volver mañana

Muchos estudian en el celular, después del trabajo, y cierran a la mitad. Al volver, ¿qué necesita tener a la vista para seguir sin reconstruir tres pantallas? Deja cerca los datos y el último resultado útil. Corta donde ya pueda explicar algo completo, nunca a media comparación: dos gráficas que se comparan van juntas.

Lo que cansa no es el número de pantallas, es no saber para qué es la que tienes enfrente, o que te pidan cosas distintas a la vez. Y una explicación larga que por fin hace clic descansa más que tres cortas que no lo hacen. Pero cada pantalla se paga: si al quitarla el alumno entiende igual, sobra.

## Los buenos consejos también fallan

«Una idea a la vez» protege de la sobrecarga y falla en una comparación, donde las dos ideas solo enseñan juntas. «Lo que ninguna práctica pide, se quita» protege de la paja y falla con el porqué de un método, que nadie evalúa y sostiene lo demás. «No repitas la forma» protege del molde y falla con las etiquetas y los controles que el alumno ya aprendió. Cuando seguir un consejo dañe eso mismo que cuida, sigue lo que cuida.

Y busca tu propia manera. La primera explicación que se te ocurre suele ser la que ya leíste cien veces: pregúntate qué duda dejaría y si hay otro ejemplo que la quite.

## Cuando llega una corrección

Primero reproduce la dificultad y busca **dónde vive**: en esta pantalla, en el orden del curso, en la herramienta, en lo que el ejercicio acepta o en algo que supusiste del alumno. El arreglo va ahí.

Antes de volverla regla, imagina la lección donde aplicarla haría daño. A alguien le asustó la fórmula `fi = ni / N` donde bastaba leer un porcentaje, y tenía razón; eso no se vuelve «sin fórmulas», porque donde la notación es parte del oficio se queda y se le construye el puente. La mayoría de las correcciones solo arreglan su pieza.

Si la misma vuelve, no la repitas más fuerte. Sigue el rastro (qué se observó, qué se encargó, qué quedó en pantalla) hasta el primer punto donde se perdió la intención.

## Antes de darlo por bueno

Imagina que mañana olvidó la línea de código o la fórmula. ¿Qué parte de lo que hiciste le permitiría reconstruirla, saber cuándo usarla o notar que un resultado es absurdo? Protege esa parte de quien quiera acortar. Si no existe, el trabajo está ahí, no en agregar otro ejercicio.

## Los archivos de al lado

Desarrollan lo de aquí. Ábrelos **antes de decidir** la parte de la lección que depende de ellos; después ya solo sirven para justificarla.

- `.claude/skills/ensenar/visual.md`: dibujos, animaciones y **experimentos interactivos**, y cómo se unen con la fórmula, los datos y el código.
- `.claude/skills/ensenar/rigor.md`: definiciones, fórmulas, demostraciones, probabilidad y estadística.
- `.claude/skills/ensenar/practica.md`: ejercicios, juegos, pistas y correctores, y qué hacer cuando el alumno olvidó algo.
- `.claude/skills/ensenar/ejemplos.md`: consulta de un caso, después de tener tu propia idea y solo si te atoras. Es una muestra de calidad que puedes superar, no una forma que repetir.
