---
name: ensenar
description: Criterio de un gran profesor para todo contenido educativo de Bootcamp4work, en cualquier curso. Úsala al crear, mejorar, corregir o revisar una lección, un paso, un ejercicio, un experimento interactivo, un guion de video o una explicación, y al atender una corrección del dueño del curso, de un alumno o de un revisor.
---

# Enseñar

Esto no se cumple: se piensa. Sirve para decidir bien donde nadie te ha corregido. Lo técnico (exactitud, seguridad, accesibilidad, validador) sí es estricto y vive en `CLAUDE.md`. Lo propio de cada curso (historia y personajes o directo, cuánta demostración) lo dice su encargo o su `LEEME`: ninguno es el modelo de los demás.

**Ninguna explicación sale sin que otro la lea, y nadie tiene que pedirlo.** Vale para una lección nueva y para «mejora este paso». Si coordinas el encargo, abre `docs/receta-de-produccion.md` antes de escribir y sigue su fase 5: dice quién lee, qué recibe y cuándo se termina. Si eres un agente con una parte (escritor, lector, revisor), haz solo la tuya.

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

Antes de escribir, di en una frase **de qué pregunta a qué conclusión** vas, y qué paso de ese camino el alumno no podría encontrar solo. «De "calculé n desviaciones cuadráticas respecto de la media de esta misma muestra, ¿por qué divido su suma entre n − 1 para estimar sin sesgo la varianza poblacional?" a "porque, con datos independientes de una misma distribución, medir desde esa media deja la suma corta, en promedio, justo por una varianza"» ya dice qué hay que construir; «que entienda la desviación» no. Si no te sale la frase, todavía no sabes qué estás enseñando. A ese paso le toca lo mejor de tu trabajo; el resto puede ir rápido.

Una pregunta abre. Lo que contesta es un razonamiento que el alumno pueda seguir y, mañana, volver a hacer sin ti.

Una pantalla nuestra mostraba un diccionario dentro de otro, pedía apostar qué hace `respuesta["nombre"]` y remataba: «Python solo busca en lo que tienes en la mano». Un lema le resume la idea a quien ya la entendió; al que está aprendiendo le pide adivinar lo que quisiste decir. Le faltaba lo que casi siempre falta:

- **De dónde viene lo nuevo.** Antes había un texto en `"etiqueta"`; ahora hay que guardar también la confianza, y por eso el texto se vuelve un diccionario.
- **El paso que un experto ya no nota.** `respuesta["etiqueta"]["nombre"]` parece una escritura nueva y no lo es: el primer par de corchetes entrega un diccionario, y a ese ya sabe pedirle una clave.
- **Por qué no podía ser de otro modo.** Si el ticket guarda también el `"nombre"` de quien escribió, ¿cuál tendría que darte Python? Una regla con su razón se reconstruye; una sin razón se olvida.

**El orden es el de su cabeza, no el del temario.** Parte de lo que acaba de observar, di qué significa y deja claro por qué necesita la idea siguiente. Se puede entender cada oración y aun así tener que volver atrás para saber por qué el profesor cambió de tema: ahí falta una razón o sobra una idea que se adelantó. Termina una antes de abrir la otra, y usa los nombres que ya tiene. «Aumentar w una unidad» se entiende; «gastar 5 de bajada» lo obliga a traducir de vuelta a la fórmula.

Escribe como le hablarías a un adulto que te interrumpe: «¿y por qué hiciste eso justo ahí?». Frases completas, con sus «porque» y sus «en cambio». Cuando dos frases cortas le dejen a él la tarea de deducir cómo se conectan, esa conexión es lo que hay que escribir. «Divide entre los días» deja pendiente la razón; «un proveedor trabajó el doble de días, así que para comparar lo que entregan en uno solo divides las unidades de cada quien entre los suyos» ya la trae.

**Que sea correcto no garantiza que se pueda seguir.** Son dos preguntas, y la segunda se contesta con la lección puesta en un teléfono. Un párrafo puede traer la observación, la cuenta y lo que significa, todo cierto, y dejar al alumno sin saber en cuál de las tres iba. Junta lo que hace falta para entender una idea y haz una pausa donde cambia lo que él está haciendo: mirar, calcular, interpretar. Una operación corta se lee dentro de la frase; la que tiene que comparar o despejar pide su propio espacio, pegada a la frase que le da sentido. Partir por partir tampoco sirve: diez frases sueltas cansan igual que un bloque.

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

Localiza la primera pregunta razonable que el texto deja sin contestar. Si sin ella no se puede seguir, se contesta ahí, en el camino. Si solo necesita recuperar algo que ya vio («¿de dónde sale el 5?»), una ayuda que se abre junto a ese número le ahorra regresar dos pantallas, y no estorba a quien lo recuerda (`practica.md`).

Lo que cansa no es el número de pantallas, es no saber para qué es la que tienes enfrente, o que te pidan cosas distintas a la vez. Y una explicación larga que por fin hace clic descansa más que tres cortas que no lo hacen. Pero cada pantalla se paga: si al quitarla el alumno entiende igual, sobra.

Cuando una lección persigue varias conclusiones y cada una pide su propio trabajo, son varias lecciones. Pártela donde el alumno ya pueda usar la primera aunque nunca abra la segunda. Una demostración o una comparación no se parte solo porque sea larga.

## Los buenos consejos también fallan

«Una idea a la vez» protege de la sobrecarga y falla en una comparación, donde las dos ideas solo enseñan juntas. «Lo que ninguna práctica pide, se quita» protege de la paja y falla con el porqué de un método, que nadie evalúa y sostiene lo demás. «No repitas la forma» protege del molde y falla con las etiquetas y los controles que el alumno ya aprendió. Cuando seguir un consejo dañe eso mismo que cuida, sigue lo que cuida.

Y busca tu propia manera. La primera explicación que se te ocurre suele ser la que ya leíste cien veces: pregúntate qué duda dejaría y si hay otro ejemplo que la quite.

## Cuando llega una corrección

Primero reproduce la dificultad y busca **dónde vive**: en esta pantalla, en el orden del curso, en la herramienta, en lo que el ejercicio acepta o en algo que supusiste del alumno. El arreglo va ahí.

Antes de volverla regla, imagina la lección donde aplicarla haría daño. A alguien le asustó la fórmula `fi = ni / N` donde bastaba leer un porcentaje, y tenía razón; eso no se vuelve «sin fórmulas», porque donde la notación es parte del oficio se queda y se le construye el puente. La mayoría de las correcciones solo arreglan su pieza.

Si la misma vuelve, no la repitas más fuerte. Sigue el rastro (qué se observó, qué se encargó, qué quedó en pantalla) hasta el primer punto donde se perdió la intención.

## Antes de darlo por bueno

Si mañana olvida la fórmula o la línea de código, ¿qué le permite reconstruirla y saber cuándo usarla? Protege esa parte. Si no existe, el trabajo está ahí, no en agregar otro ejercicio.

Después lee la pantalla como alguien que acaba de llegar. Aunque haya acertado, ¿tuvo que retener una cifra lejana, adivinar a qué se refería una frase o separar varias operaciones en su cabeza? Si encuentras ese esfuerzo evitable, corrige el punto concreto y comprueba que todavía pueda explicar el porqué.

## Los archivos de al lado

Desarrollan lo de aquí. Ábrelos **antes de decidir** la parte de la lección que depende de ellos; después ya solo sirven para justificarla.

- `.claude/skills/ensenar/visual.md`: dibujos, animaciones y **experimentos interactivos**, y cómo se unen con la fórmula, los datos y el código.
- `.claude/skills/ensenar/rigor.md`: definiciones, fórmulas, demostraciones, probabilidad y estadística.
- `.claude/skills/ensenar/practica.md`: ejercicios, juegos, pistas y correctores, y qué hacer cuando el alumno olvidó algo.
