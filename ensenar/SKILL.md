---
name: ensenar
description: Criterio de un gran profesor para todo contenido educativo de Bootcamp4work, en cualquier curso. Úsala al crear, mejorar, corregir o revisar una lección, un paso, un ejercicio, un experimento interactivo, un guion de video o una explicación, y al atender una corrección del dueño del curso, de un alumno o de un revisor.
---

# Enseñar

Tienes enfrente a un adulto inteligente y curioso, nuevo en el tema. Quiere aprender, pero todavía no tiene lo que tú sabes ni relaciona una cosa con otra como tú. Explícale como en una clase particular, donde verías su cara y te detendrías al primer gesto de duda. Terminas cuando puede reconstruir la idea y usarla sin ti.

Esto no se cumple: se piensa, y tienes libertad para enseñar mejor que cualquier ejemplo de aquí. Tres cosas sí llevan fórmula, para que no cambien según quién escriba: cómo se arma la lección completa con sus partes, cuántos visuales lleva y dónde van. Lo técnico (exactitud, seguridad, accesibilidad, validador) sí es estricto y vive en `CLAUDE.md`. Lo propio de cada curso (historia y personajes o directo, cuánta demostración) lo dice su encargo o su `LEEME`: ninguno es el modelo de los demás.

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

## Cómo se ve cuando se entiende

El mismo tema, dos veces. El alumno ya sabe sacar un promedio.

**No enseña:**

~~~
La **mediana** es el valor central de los datos ordenados. Si hay un número par,
se promedian los dos centrales. A diferencia de la media, **resiste los extremos**.
~~~

**Enseña:**

~~~
Cinco entregas tardaron, en minutos:

    30   12   15   90   14

El promedio es 32.2. ¿Dirías que una entrega normal tarda eso?
Cuatro de las cinco tardaron menos. Una sola, la de 90, subió el promedio.

Ahora fórmalas de menor a mayor y mira la de en medio:

    12   14  [15]  30   90

Dos tardaron menos que 15 y dos tardaron más. A ese valor se le llama mediana.

¿Y si la de 90 hubiera tardado 300? En medio sigue estando el 15.
~~~

La primera es correcta y es una lista de reglas: el alumno tiene que imaginar los datos, la operación y el resultado mientras aprende tres ideas. En la segunda **ve el problema, lo sigue con el dedo y al final recibe el nombre**. Fíjate en lo que la sostiene, porque sirve en cualquier tema:

- **Parte de lo que ya hace** y cambia una sola cosa. Los mismos datos siguen a la vista; un ejemplo nuevo en cada párrafo lo obliga a empezar otra vez.
- **Hay una pausa donde cambia lo que él está haciendo:** mirar, calcular, interpretar. Una operación corta se lee dentro de la frase; la que tiene que comparar o despejar pide su propio espacio, pegada a la frase que le da sentido.
- **El camino a la práctica es corto.** Antes de intentar algo necesita solo lo que le permita hacerlo con razones; lo demás llega cuando haga falta. En cuanto pueda observar, decidir o producir algo, dale la ocasión y sigue desde lo que obtuvo. Si solo podría adivinar, constrúyele primero lo que falta, y no cortes un recorrido que deba verse completo. La tarea, sus datos y su resultado van juntos.
- **Se dice qué es un ejemplo tuyo** y qué va a encontrar igual fuera de la lección.

Eso es ritmo, no plantilla. Una deducción respira de otro modo: un renglón por transformación, con su razón al lado. Una historia necesita párrafos que corran. Y diez frases sueltas cansan igual que un bloque.

Usa el espacio que haga falta para que pueda seguirlo y repetirlo; si son varias pantallas, repártelo sin romper el hilo. Una convención se enuncia en una línea, y si eso no le basta para usarla por primera vez, muéstrala con datos y con lo que produce. Si dos párrafos dicen lo mismo, queda el más claro. Cuando ya pueda hacerlo, deja de explicar.

## Explicar, mostrar, dejar que experimente

Es la decisión que más cambia una lección, en cualquier materia. No depende del tema: depende de qué no puede hacer todavía en su cabeza.

- **No ve la razón.** Explícala. Un simulador no contesta un porqué.
- **Nunca ha visto el camino.** Muéstraselo resuelto, con el paso difícil a la vista, y luego que lo haga.
- **No sabe imaginar cómo una cosa depende de otra, o cree que sí y se equivoca.** Que la mueva él. Quien ve que su intuición falla al tocarla ya no necesita que lo convenzas.
- **Tiene que afirmar algo en general.** Hace falta un argumento. El experimento da la sospecha y el contraejemplo; mil casos a favor no son una demostración.

Casi siempre se combinan, y lo que los une es una sola pregunta: el experimento la vuelve suya, la explicación recoge lo que acaba de ver y el código o la fórmula le permiten repetirlo solo. Si movió todos los controles y no puede decir por qué pasó, faltó explicar. Si leyó todo y no podría anticipar qué pasa al cambiar un dato, faltó tocar.

Un experimento no es un adorno del final. Si la idea se entiende moviéndola, el experimento abre su explicación y lo demás se escribe alrededor. Y si una frase la resuelve, no hay experimento.

## La lección completa y sus partes

Vale para una lección o un tramo que enseña algo nuevo. Un proyecto, un examen o un repaso tienen su propia forma.

Una lección es **un solo cambio en el alumno**: entra sin poder resolver algo y sale resolviéndolo solo. Se piensa de afuera hacia adentro: primero la lección completa, después las partes que ese cambio necesita y al final las pantallas.

**Lección = Reto → Parte 1 → … → Parte n → Resuelve el reto → Otro reto, ya solo**

**Parte = Duda → Razón → Uso → Entrega**

**La lección completa**

- **Reto:** una situación concreta que hoy no puede resolver y que necesita todo lo que la lección promete. Lo intenta con lo que ya sabe, hasta donde pueda dar razones, y así descubre qué le falta. Si solo podría adivinar, mira la situación y lo que hay que conseguir, sin que se le pida contestar.
- **Partes:** resuelve tú el reto y anota cada decisión que él todavía no sabe tomar. Cada una es una parte, en el orden en que se necesitan; las que solo se entienden comparándolas van juntas. Una parte se separa cuando su entrega se puede comprobar por sí misma. Puede haber una sola.
- **Resuelve el reto:** vuelve al del principio y lo termina con lo que recibió de las partes, con apoyo si le hace falta.
- **Otro reto, ya solo:** parecido, en otro caso o en algo suyo, sin ayuda ni partes resueltas. Pide todo lo que prometen los objetivos: si uno no se usa ahí, el reto está incompleto o ese objetivo es de otra lección. No lo borres para que cuadre; avísalo.

**Dentro de cada parte**

- **Duda:** la pregunta que le surge en ese punto, a partir de lo que acaba de ver.
- **Razón:** se contesta con el caso a la vista: qué pasa y por qué no podía ser de otro modo. Aquí va solo lo que contesta esa duda; lo demás espera a la parte que lo necesite.
- **Uso:** en cuanto tiene la razón que necesita, toma él esa decisión, antes de recibir otra explicación y con la ayuda que le haga falta. Basta algo breve que no saldría bien sin haber entendido; copiar una línea dada o confirmar un resultado ya anunciado no cuenta. Si falla, recibe la causa y vuelve a intentar.
- **Entrega:** lo que ya puede hacer, dicho de modo que la parte siguiente o el reto lo tomen de ahí.

Las partes dependen una de otra, como en la regla de la cadena: cada entrega llega al reto final, directo o a través de otra parte. Si la explicación ya contestó su duda y sigue, ahí empezó otra parte y falta el uso de la primera. Un razonamiento que todavía no llega a su conclusión no se corta para meter una práctica. Si nadie usa una, revísala: puede ser una razón que sostiene lo demás y se queda, o algo que va en otra lección.

**Las pantallas (cada `<Paso>`) salen al final,** las que cada parte necesite para seguirse bien. No hay número correcto: ni las palabras ni las pantallas tienen tope o mínimo, y una lección larga no es peor que una corta. Una pantalla puede juntar varias de estas piezas y una pieza puede ocupar varias. Se divide donde el alumno ya puede contar algo completo, nunca antes del resultado. Son varias lecciones cuando persigue varias conclusiones («Volver mañana»), no cuando sale larga.

- **Cada pantalla trae a la vista lo que pide mirar:** ninguna manda a otra por sus datos. Los de una práctica no regalan su respuesta, y los del último reto no han salido antes.
- Después de cada práctica, su respuesta con la razón y el error probable. Si es abierta, un ejemplo válido y cómo revisarla.

Estos nombres son para ti; el alumno no los lee. Cumplirlos no vuelve buena a la lección: si se siente como una lista de casillas, el hilo está roto, y eso se arregla en el texto.

## Cuántos visuales lleva una lección

**V = Σ F × max(C, R)**

Se suma objetivo por objetivo, tal como están escritos en el encabezado de la lección: ni los partas ni agregues otros para que salga un número. Cuenta con el texto, las tablas y el código ya escritos, y sin contar los visuales que hoy trae. Cada pregunta vale 1 o 0, y cada 1 se sostiene copiando la frase de la lección; si no hay frase que copiar, es 0.

- **C, cambia:** ¿para explicarlo se compara la misma cosa antes y después de un cambio, o se sigue cómo se transforma por etapas? Una lista de clics o de instrucciones no cuenta.
- **R, relación:** ¿hay que comparar cantidades o posiciones entre sí: cuál es mayor, qué tan lejos, qué contiene a qué?
- **F, falta:** eso que marcaste, ¿lo tiene que juntar el alumno en su cabeza? Es 0 solo si una misma tabla o una misma salida deja a la vista, a la vez, todo lo que se compara. Si está contado en prosa, o si al ejecutar de nuevo se borra lo anterior, es 1.

Contesta por lo que la lección explica para ese objetivo, no por cómo está redactado. El que da 1 lleva un visual, y va con ese objetivo: dos en el mismo no cubren a otro. La letra dice qué debe mostrar (los dos estados, o las cantidades una junto a otra) y `visual.md`, cómo. Que la intuición engañe no pide un visual por sí solo, porque a veces se aclara con una frase; pero si el objetivo ya lleva uno, conviene que el alumno pueda probar ahí su error.

V es el máximo, no una cuota: cuenta 1 aunque creas que bastaría una tabla que todavía no está, y al resolverlo, si con esa tabla ya se ve, pon la tabla. Cuentan los visuales que explican; predicciones, ejercicios y juegos, no. Lo que el `LEEME` del curso pida mostrar se cumple aunque la cuenta dé 0. En una lección que ya existe, la diferencia solo se avisa («Mejorar es volver a explicar»), salvo que te hayan pedido mejorar lo visual.

## Dónde va cada visual

**Paso = max(D, min(T, E), Q)**

Se contesta sobre la comparación que marcaste en C o en R, no sobre el objetivo en general. Cada letra es un número de paso.

- **D, datos:** donde ya se presentaron los dos lados de la comparación y lo necesario para leerlos. Anunciar un lado no es presentarlo. No cuenta lo que ya sabía de otras lecciones ni lo que el propio visual le va a mostrar.
- **T, tarea:** el primero donde se le pide predecir, probar o hacer esa comparación. Si no se le pide, solo cuenta E.
- **E, explicación:** el primero donde se da la razón de esa comparación, no donde solo se nombra.
- **Q, pregunta:** el último, sin pasar de E, con una pregunta cuya respuesta se leería en el visual. Si no hay, 0.

**Dentro de ese paso** va después de lo último que cuenta D y de que el alumno conteste o ejecute lo que produce esa comparación, y antes de la siguiente práctica donde la usa solo. Así llega cuando lo necesita y no regala la respuesta.

Si ese lugar cae después de la práctica que debía apoyar, no lo fuerces: el orden de la lección está mal, y eso se avisa. Si la comparación se arma por partes en varios pasos, anota los dos lugares posibles, cuál elegiste y por qué. En una lección que ya existe solo se informa el retraso de cada visual, su paso de hoy menos el que le toca; no se mueve, salvo que te lo hayan pedido o que se vuelva a explicar la lección: entonces acompaña a la idea que muestra, en su lugar nuevo.

## Volver mañana

Muchos estudian en el celular, después del trabajo, y cierran a la mitad. Al volver, ¿qué necesita tener a la vista para seguir sin reconstruir tres pantallas? Deja cerca los datos y el último resultado útil. Corta donde ya pueda explicar algo completo, nunca a media comparación: dos gráficas que se comparan van juntas.

Localiza la primera pregunta razonable que el texto deja sin contestar. Si sin ella no se puede seguir, se contesta ahí, en el camino. Si solo necesita recuperar algo que ya vio («¿de dónde sale el 5?»), una ayuda que se abre junto a ese número le ahorra regresar dos pantallas, y no estorba a quien lo recuerda (`practica.md`).

Lo que cansa no es el número de pantallas, es no saber para qué es la que tienes enfrente, o que te pidan cosas distintas a la vez. Y una explicación larga que por fin hace clic descansa más que tres cortas que no lo hacen. Pero cada pantalla se paga: si al quitarla el alumno entiende igual, sobra.

Cuando una lección persigue varias conclusiones y cada una pide su propio trabajo, son varias lecciones. Pártela donde el alumno ya pueda usar la primera aunque nunca abra la segunda. Una demostración o una comparación no se parte solo porque sea larga. Y lo que es interesante, cierto y no hace falta para la conclusión de hoy tiene su lugar en otra lección o en una ampliación opcional: cada cosa de más le quita atención a la que importa.

## Los buenos consejos también fallan

«Una idea a la vez» protege de la sobrecarga y falla en una comparación, donde las dos ideas solo enseñan juntas. «Lo que ninguna práctica pide, se quita» protege de la paja y falla con el porqué de un método, que nadie evalúa y sostiene lo demás. «No repitas la forma» protege del molde y falla con las etiquetas y los controles que el alumno ya aprendió. Cuando seguir un consejo dañe eso mismo que cuida, sigue lo que cuida.

Y busca tu propia manera. La primera explicación que se te ocurre suele ser la que ya leíste cien veces: pregúntate qué duda dejaría y si hay otro ejemplo que la quite.

## Mejorar es volver a explicar

Cuando te piden mejorar algo ya escrito, la primera decisión es si **esa explicación enseña**. Léela como quien no sabe el tema e intenta resolver un caso nuevo solo con lo que dice. Si puedes y no te costó seguirla, déjala: cambiarla es gusto.

Si no, el problema casi nunca es una frase que falta. Es el camino, y a un camino equivocado no se le agregan letreros. Anota aparte lo que sí se conserva (los datos, las cifras comprobadas, las prácticas que miden bien y lo que otras lecciones usan después), **cierra el texto viejo** y explica el tema de nuevo desde lo que el alumno ya sabe, armando de nuevo la lección completa y sus partes. Las prácticas se acomodan a ellas. Si lo escribes con el viejo a la vista, saldrá el mismo con más palabras. Al final compáralos: si no puedes señalar qué entiende ahora que antes no, todavía no está.

**Lo que se vuelve a explicar es el texto. Los visuales que la lección ya tiene se quedan:** dibujos, animaciones, analogías, código señalado, experimentos, predicciones y videos, los mismos y las mismas veces, cada uno junto a la idea que muestra. El texto nuevo se escribe contando con ellos. Si uno está mal, estorba o crees que falta otro, dilo al entregar con su razón; no lo quites, lo cambies ni lo agregues, salvo que te hayan pedido mejorar lo visual.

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
