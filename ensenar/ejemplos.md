<!-- De la guía que el dueño del curso aprobó el 25-dic-2026. Consulta puntual: no son plantillas ni secuencias. -->
# Ejemplos de enseñanza

Ten primero tu propia idea; ven aquí si te atoras y lee solo el caso que se parezca a tu dificultad. Las notas para el escritor no van en la lección, y ninguna forma de estas es requisito.

| Si la dificultad es… | Caso |
|---|---|
| pasar de una estructura conocida a una nueva | 1 y 2 |
| entre qué se divide | 3 |
| justificar una fórmula | 4 |
| una métrica que engaña | 5 |
| qué pasa cuando algo falla | 6 |
| una habilidad que se demuestra hablando | 7 |

## 1 · AI Engineering 2.3 · Datos dentro de datos

### Primera vista del alumno · ¿Qué sucede cuando un diccionario contiene otro?

Hasta ahora hemos usado diccionarios para guardar información mediante claves y valores. Imagina que alguien escribe al equipo de soporte porque no puede entrar a su cuenta. A esta solicitud de ayuda la llamamos *ticket*.

Podríamos guardar su número y la categoría que le asignó nuestro modelo de inteligencia artificial de esta manera.

~~~python
respuesta = {
    "ticket": "T-402",
    "etiqueta": "cuenta"
}

print(respuesta["etiqueta"])
~~~

Al ejecutar el código obtenemos `cuenta`. La clave `"etiqueta"` guarda directamente ese texto.

Ahora queremos guardar también el nivel de confianza que el modelo asignó a su clasificación. Como ese dato describe la etiqueta, podemos guardar ambos valores juntos.

~~~python
respuesta = {
    "ticket": "T-402",
    "etiqueta": {
        "nombre": "cuenta",
        "confianza": 0.78
    }
}
~~~

Fíjate en lo que cambió después de `"etiqueta"`. Donde antes teníamos un texto, ahora se abre otra llave `{`. Dentro de ella hay un segundo diccionario con dos datos relacionados.

Cuando una estructura contiene otra de esta forma, decimos que los datos están **anidados**.

Queremos recuperar el texto `"cuenta"`. Como podemos ver la clave `"nombre"`, parece razonable intentar lo siguiente.

~~~python
print(respuesta["nombre"])
~~~

**¿Qué crees que mostrará Python?**

- El texto `"cuenta"`.
- El diccionario completo de la etiqueta.
- Un error porque no encontró la clave.

### Al responder · Si «nombre» está ahí, ¿por qué no lo encuentra?

Python muestra `KeyError: 'nombre'`. La palabra *key* significa «clave». En este caso, el mensaje indica que Python no encontró esa clave en el diccionario donde la buscó.

Mira las dos claves que están directamente dentro de `respuesta`. Son `"ticket"` y `"etiqueta"`. La clave `"nombre"` pertenece al diccionario que guardamos en `"etiqueta"`.

**Al pedir una clave, Python busca en el diccionario que le indicaste.** No recorre automáticamente todos los diccionarios que hay dentro.

Probemos la misma instrucción que usamos al principio.

~~~python
print(respuesta["etiqueta"])
~~~

Esta vez obtenemos el diccionario completo.

~~~text
{'nombre': 'cuenta', 'confianza': 0.78}
~~~

Ya tenemos el diccionario que contiene `"nombre"`. Para verlo con calma, guardémoslo en una variable.

~~~python
etiqueta = respuesta["etiqueta"]
print(etiqueta["nombre"])
~~~

El resultado es `cuenta`. Si reemplazamos la variable `etiqueta` por la expresión que guardamos en ella, podemos escribirlo en una sola línea.

~~~python
print(respuesta["etiqueta"]["nombre"])
~~~

El primer par de corchetes nos da el diccionario interno. El segundo nos da el nombre. A la secuencia de accesos que seguimos para llegar al dato la llamamos **ruta de acceso**.

### Ahora inténtalo tú

El equipo quiere revisar las clasificaciones que tengan una confianza baja. Antes de compararlas, necesita obtener el valor de confianza de este ticket.

Modifica la última línea para que muestre ese número. ¿Qué parte de la ruta puedes conservar y cuál necesitas cambiar?

**Pista si la pide.** ¿En cuál de los dos diccionarios aparece la clave que buscas?

### Nota para el escritor

Conservo los mismos nombres antes y después. Así el alumno puede descubrir que una instrucción idéntica devuelve un resultado distinto porque cambió el valor guardado. La variable intermedia explica de dónde sale el segundo par de corchetes. Si usas un visual, muestra qué diccionario está consultando Python y qué recibe en cada acceso. No hace falta repetir lo mismo en una tabla y una animación.

La segunda consulta es práctica cercana. Para comprobar transferencia, cambia la estructura y pide localizar un dato nuevo. Si el alumno puede saltar la predicción, deja accesible después el ejemplo de los dos accesos. Mantén en la celda la definición completa que necesita para ejecutarlo.

## 2 · De diccionarios a listas · Cuando una duda merece solo unas líneas

### Para el alumno

Ahora el modelo nos devuelve dos etiquetas posibles, ordenadas de mayor a menor confianza.

~~~python
respuesta = {
    "etiquetas": [
        {"nombre": "cuenta", "confianza": 0.78},
        {"nombre": "pagos", "confianza": 0.19}
    ]
}
~~~

Tal vez quieras escribir `respuesta["etiquetas"]["nombre"]`. Antes de continuar, mira qué obtienes con `respuesta["etiquetas"]`.

Recibes una **lista** con dos diccionarios, y a una lista no se le pide una clave: se le pide una posición. Además, los dos diccionarios tienen una clave llamada `"nombre"`. ¿De cuál quieres obtenerla?

Si te interesa la primera etiqueta, elige la posición `0`. Ahora sí tendrás un diccionario al que puedes pedirle su nombre.

~~~python
primera = respuesta["etiquetas"][0]
print(primera["nombre"])
~~~

La ruta completa es `respuesta["etiquetas"][0]["nombre"]`. ¿Cómo obtendrías el nombre de la segunda opción?

### Nota para el escritor

Esta explicación responde a una duda concreta del paso siguiente. Es preferible a repetir la teoría de listas y diccionarios. Sustituye «qué tienes en la mano» por el valor real que devuelve Python. Si el alumno ya distingue ambos tipos, deja que lo demuestre directamente.

## 3 · Data Analytics · ¿Por qué al promediar dos porcentajes obtuvimos una cifra equivocada?

### Para el alumno

Dos equipos atendieron solicitudes de soporte. El primero resolvió el 90 % y el segundo, el 50 %. Tu compañero promedia los porcentajes y reporta que se resolvió el 70 % de todas las solicitudes.

Antes de enviar el informe, revisas cuántas solicitudes atendió cada equipo.

| Equipo | Recibidas | Resueltas | Porcentaje resuelto |
|---|---:|---:|---:|
| A | 10 | 9 | 90 % |
| B | 90 | 45 | 50 % |

Imagina que colocamos juntas todas las solicitudes. Ahora tenemos 100. ¿Cuántas se resolvieron? El equipo A resolvió 9 y el B resolvió 45. En total se resolvieron **54 de 100**, es decir, el **54 %**.

¿De dónde salió entonces el 70 %? Al promediar 90 % y 50 % le dimos la misma importancia a cada equipo. Ese cálculo responde a la pregunta «¿cuál es el promedio de las tasas de los dos equipos?». Para conocer la proporción de solicitudes resueltas, cada solicitud debe contar por igual.

Podemos recuperar el 54 % incluso si solo tenemos los porcentajes y el número de solicitudes de cada equipo.

$$
\frac{10(0.90)+90(0.50)}{10+90}=0.54
$$

Esto se llama **promedio ponderado**. El peso de cada porcentaje es el número de solicitudes que representa. El equipo B atendió nueve veces más solicitudes, así que su tasa influye nueve veces más en el resultado global.

**Para decidir.** Si mañana los equipos intercambiaran sus volúmenes de trabajo y conservaran sus tasas, ¿el porcentaje global subiría o bajaría? Intenta anticiparlo antes de calcularlo.

### Nota para el escritor

La nueva tasa sería 86 %. El promedio simple seguiría en 70 %. La sorpresa ayuda a distinguir qué pregunta responde cada operación. El concepto merece una fórmula porque conecta directamente los porcentajes con sus denominadores.

## 4 · Data Scientist · ¿Por qué dividimos entre n − 1 al estimar la varianza?

### Para el alumno · Una decisión que cambia el resultado

Supón que observaste tres tiempos de espera, en minutos, de 2, 4 y 6. Su media es 4. Para medir qué tan dispersos están, calculamos cuánto se aparta cada tiempo de esa media y elevamos la diferencia al cuadrado.

| Tiempo | Diferencia respecto de 4 | Diferencia al cuadrado |
|---:|---:|---:|
| 2 | −2 | 4 |
| 4 | 0 | 0 |
| 6 | 2 | 4 |

La suma de la última columna es 8. Si queremos describir la dispersión de esos tres tiempos, el promedio de sus desviaciones cuadradas es $8/3$, aproximadamente $2.67$ minutos cuadrados.

Ahora cambia la pregunta. Esos tres tiempos son una muestra aleatoria de un proceso que genera miles de tiempos de espera. Queremos estimar la varianza de ese proceso. Para obtener el estimador insesgado habitual dividimos entre $3-1$ y obtenemos $4$ minutos cuadrados.

¿Por qué necesitamos corregir el cálculo si usamos exactamente los mismos datos?

### La media que calculamos tiene una ventaja

Imagina que alguien propone medir las distancias respecto de 5 en lugar de 4. La suma sería

$$
(2-5)^2+(4-5)^2+(6-5)^2=11.
$$

Al usar 4 obtuvimos 8. De hecho, la media de la muestra es el número que hace **lo más pequeña posible** la suma de las distancias al cuadrado de esos mismos datos.

Ahí está la dificultad. Usamos los mismos datos para elegir el centro que mejor se ajusta y para medir la dispersión alrededor de ese centro. Si conociéramos la media verdadera de la población y midiéramos desde ella, la suma podría ser mayor. Al estimar el centro con la propia muestra, tendemos a subestimar la varianza si dividimos entre $n$.

Todavía queda la pregunta más interesante. ¿Por qué la corrección exacta es restar uno?

### Demostración · ¿Cuánta dispersión dejamos de contar en promedio?

Supongamos que $X_1,\ldots,X_n$ son observaciones independientes de la misma distribución, con media $\mu$, varianza finita $\sigma^2$ y $n>1$. Usaremos $\bar X$ para la media de la muestra. El símbolo $\mathbb E$ representa la esperanza, el promedio teórico que obtendríamos al repetir el muestreo.

La distancia de una observación a la media poblacional se puede separar en dos partes.

$$
X_i-\mu=(X_i-\bar X)+(\bar X-\mu).
$$

La primera parte mide cuánto se separa el dato de la media muestral. La segunda mide cuánto se separa esa media de la poblacional. Es la misma para todos los datos de esta muestra.

Al elevar al cuadrado y sumar, aparece un término cruzado.

$$
2(\bar X-\mu)\sum_{i=1}^{n}(X_i-\bar X).
$$

Ese término vale cero. En nuestro ejemplo, las diferencias eran $-2,0,2$. En general se cancelan porque $\sum_i X_i=n\bar X$. Por tanto,

$$
\sum_{i=1}^{n}(X_i-\mu)^2
=\sum_{i=1}^{n}(X_i-\bar X)^2+n(\bar X-\mu)^2.
$$

Esta igualdad también explica por qué la media muestral minimiza la suma. Elegir cualquier otro centro agrega un cuadrado multiplicado por $n$, que nunca puede ser negativo.

Para saber qué ocurre al repetir el muestreo, tomamos esperanzas. Cada término de la izquierda tiene esperanza $\sigma^2$ por definición de varianza. Los $n$ términos juntos aportan $n\sigma^2$.

¿Cuánto aporta el último término de la derecha? Como la media muestral tiene esperanza $\mu$, la esperanza de $(\bar X-\mu)^2$ es la varianza de $\bar X$. La independencia permite sumar las varianzas de las observaciones. Al dividir la suma de observaciones entre $n$, su varianza queda dividida entre $n^2$.

$$
\operatorname{Var}(\bar X)
=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(X_i)
=\frac{n\sigma^2}{n^2}
=\frac{\sigma^2}{n}.
$$

Por eso, el término que dejamos fuera al medir desde la media muestral aporta, en promedio, $n(\sigma^2/n)=\sigma^2$. Al despejar queda

$$
\mathbb E\left[\sum_{i=1}^{n}(X_i-\bar X)^2\right]
=n\sigma^2-\sigma^2=(n-1)\sigma^2.
$$

Ahora podemos ver de dónde sale el divisor. Para que el resultado tenga esperanza $\sigma^2$, dividimos entre $n-1$.

$$
S^2=\frac{1}{n-1}\sum_{i=1}^{n}(X_i-\bar X)^2.
$$

Eso significa que $S^2$ es un **estimador insesgado** de la varianza poblacional bajo estos supuestos. El 4 que obtuvimos es una estimación concreta. Podría estar por encima o por debajo de la varianza verdadera.

### Para comprobar si entendiste el razonamiento

Un sensor se calibró durante años y conocemos la media poblacional exacta $\mu$. Si calculamos las desviaciones respecto de esa media conocida, ¿qué divisor usarías para estimar la varianza sin sesgo? Señala qué parte de la demostración justifica tu respuesta.

### Nota para el escritor

Con la media verdadera conocida, la esperanza de la suma de desviaciones cuadradas respecto de ella es $n\sigma^2$, de modo que corresponde dividir entre $n$. La pregunta distingue recordar una receta de comprender por qué funciona.

Esta demostración presupone esperanza, varianza e independencia. Si ya se practicaron, enlaza lo necesario. Si faltan, ofrece primero la intuición y construye esos prerrequisitos antes de exigir la demostración. Si el temario exige demostrar, conserva el desarrollo en el recorrido principal. En celular, reparte la explicación por preguntas matemáticas completas. No reduzcas el argumento a «se pierde un grado de libertad».


## 5 · AI Engineering · Un modelo con 98 % de aciertos que deja pasar todas las urgencias

### Para el alumno

Son las nueve de la mañana y tienes cien solicitudes pendientes. Dos requieren atención inmediata. Pruebas un modelo para encontrarlas y el informe dice que acertó en el 98 % de los casos.

Abres la bandeja de urgencias. Está vacía.

¿Cómo pudo acertar tanto y dejar pasar las dos solicitudes que más te importaban?

Revisas las predicciones y encuentras que el modelo clasificó **todas** las solicitudes como normales. Acertó en las 98 que eran normales y falló en las dos urgentes.

Cuando calculamos la **exactitud** (*accuracy*), contamos cuántas decisiones fueron correctas entre todas las que tomó el modelo. Aquí son 98 de 100.

Para saber si el modelo sirve como alarma, interesa otra pregunta. De todas las solicitudes que realmente eran urgentes, ¿cuántas logró detectar? A esa proporción la llamamos **sensibilidad** (*recall*) de la clase urgente. Aquí detectó 0 de 2.

Pruebas una segunda versión. Ahora llegan diez alertas. Entre ellas están las dos urgencias reales. El modelo encontró las dos, aunque el equipo tuvo que revisar ocho falsas alarmas.

| Pregunta | Resultado de la segunda versión |
|---|---:|
| De las dos urgencias reales, ¿cuántas detectó? | 2 de 2 |
| De las diez alertas que recibimos, ¿cuántas eran urgentes? | 2 de 10 |

La segunda proporción es la **precisión** (*precision*) de las alertas. Las dos preguntas cuentan las mismas dos detecciones correctas. Lo que cambia es con qué grupo las comparamos.

**Te toca decidir.** Si solo hay una persona de guardia y puede revisar cinco alertas por hora, ¿qué información adicional pedirías antes de recomendar esta segunda versión?

### Nota para el escritor

La pregunta final admite varias respuestas razonables. Importan, por ejemplo, el intervalo en que llegaron las alertas, el tiempo máximo de respuesta y el costo de omitir una urgencia. Acepta argumentos defendibles. En una práctica posterior, pide calcular las métricas con datos distintos. Aquí conviene comparar conceptos estrechamente ligados. Una definición aislada de cada métrica ocultaría la diferencia entre los denominadores.

## 6 · Data Engineering · Enseñar a preguntar qué ocurre cuando algo falla

### Para el alumno

A las 8:00 un proceso intenta guardar cien pedidos. El sistema de destino confirma que recibió los primeros sesenta. Antes de enviar los demás, la conexión se interrumpe.

A las 8:05 vuelves a ejecutar el proceso desde el principio. Esta vez termina y muestra «100 pedidos procesados».

¿Podrías asegurar que ahora hay exactamente cien pedidos guardados?

Depende de lo que haga el destino cuando recibe por segunda vez un pedido que ya tenía. Si agrega cada fila que recibe, guardará de nuevo los primeros sesenta. Si comenzó vacío, terminará con 160 filas.

Imagina ahora que cada pedido tiene un identificador único y que, al recibir un pedido idéntico con un identificador ya registrado, el sistema deja la fila existente tal como estaba. Los primeros sesenta ya están ahí. Solo se agregan los cuarenta restantes.

Cuando repetir la misma operación produce el mismo estado final que ejecutarla una sola vez, decimos que esa operación es **idempotente**.

**¿Cómo lo comprobarías?** Elige un pedido que estaba entre los primeros sesenta y otro que estaba entre los últimos cuarenta. Explica qué esperarías encontrar después del reintento y qué revisarías para asegurarte de que ningún otro pedido se perdió.

### Nota para el escritor

Una tabla con cien filas podría esconder un duplicado y un pedido ausente. Contrasta los identificadores y el contenido con los esperados. Si la operación también envía correos o genera cobros, analiza esos efectos por separado. El alumno puede descubrir la necesidad de una propiedad técnica antes de conocer su nombre.

## 7 · Inglés profesional · Cuando la habilidad se demuestra hablando

### Para el alumno

Tu compañero te pregunta por un reporte que todavía no has terminado. Escucha cómo cambia la conversación entre estas dos respuestas.

> “I haven’t finished it yet.”

> “I haven’t finished it yet. I can send you the sales figures now and the full report by three.”

Las dos explican el estado del trabajo. La segunda le permite a tu compañero decidir si lo que ya tienes le sirve. En *I haven’t finished it yet*, la palabra *yet* indica que hasta este momento sigue pendiente algo que esperas terminar.

Ahora te responde:

> “I need something for a meeting in twenty minutes. What can you share?”

Respóndele en voz alta. Decide qué parte del reporte puedes ofrecer y para cuándo. Puedes usar tus propias palabras.

### Nota para el escritor

Escucha si la persona pudo manejar la petición inesperada. Si dice “I can send you the chart in ten minutes”, la respuesta puede funcionar aunque no repita *yet*. Si también se evalúa el uso de *yet*, crea otra ocasión de usarlo y distingue el logro comunicativo del gramatical.

---

## Cómo reconocer el estilo que quiere el dueño del curso

| Si el borrador dice… | Prueba explicar la idea así… |
|---|---|
| «Cada corchete abre lo que dejó el anterior». | «Con el primer par de corchetes obtuvimos una lista. Para elegir uno de sus elementos necesitamos indicar su posición». |
| «Se divide entre n−1 porque se pierde un grado de libertad». | «Si ya conoces dos de las tres desviaciones respecto de la media, la tercera queda determinada porque las tres deben sumar cero». Si el curso exige justificar el sesgo, desarrolla además la demostración. |
| «Agrega normalize=True y ejecuta». | «Hasta aquí contamos cuántas solicitudes recibió cada equipo. Ahora queremos conocer qué parte del total recibió cada uno. Con normalize=True, pandas divide cada conteo entre el total de valores contados». |
| «Si te sale KeyError, revisa la clave». | «La clave puede estar bien escrita y pertenecer a otro diccionario. Muestra el valor que obtuviste justo antes del acceso que falló. ¿Cuáles son sus claves?» |

Estos ejemplos son específicos de su contexto. Si el alumno ya comprende la razón y solo necesita localizar un botón, indícale el botón. Explicar bien también implica reconocer cuándo la explicación ya cumplió su propósito.
