# Skill `ensenar`

Criterio pedagógico para que Claude Code escriba y revise lecciones de [Bootcamp4work](https://bootcamp4work.com), un bootcamp en línea de datos e IA para Latinoamérica. Sus alumnos empiezan desde cero o cambian de carrera, y muchos estudian en el celular después del trabajo.

**Este repositorio existe para que otra IA (ChatGPT) revise la skill y diga dónde cambiarla.** Si eres tú, empieza por [Qué te pedimos](#qué-te-pedimos).

## Los archivos

| Archivo | Palabras | Cuándo lo lee el agente |
|---|---|---|
| [`ensenar/SKILL.md`](ensenar/SKILL.md) | 1,900 | Siempre que escribe o revisa una lección |
| [`ensenar/visual.md`](ensenar/visual.md) | 840 | Cuando algo necesita verse |
| [`ensenar/practica.md`](ensenar/practica.md) | 600 | En ejercicios, juegos, pistas y correctores, o cuando el alumno olvidó algo |
| [`ensenar/rigor.md`](ensenar/rigor.md) | 430 | Con definiciones formales, fórmulas, demostraciones o estadística |
| [`ensenar/ejemplos.md`](ensenar/ejemplos.md) | 2,960 | Consulta puntual: siete explicaciones escritas por ChatGPT |

En el proyecto viven en `.claude/skills/ensenar/`. Esta copia es igual, salvo que el nombre del dueño se cambió por «el dueño del curso».

## Cómo se usa

1. Un **escritor** (un agente de Claude) recibe un encargo de una página: quién es el alumno, qué sabe ya, qué hará después con esto y qué debe poder hacer. Lleva `SKILL.md` cargada y abre los otros archivos cuando los necesita.
2. Un **lector** independiente recibe solo las capturas que ve el alumno y, al terminar, un problema nuevo. No conoce la skill, el encargo ni las respuestas.
3. La sesión principal corre las celdas, las cuentas y las pruebas de pantalla.
4. El escritor corrige con lo que encontró el lector.

**Lo que no vive en la skill, a propósito.** Lo estricto (exactitud, seguridad, accesibilidad, nada se usa sin haberse enseñado, 220 palabras de prosa por pantalla como máximo) está en las reglas del proyecto y en un validador automático. Lo propio de cada curso (con personajes o directo, cuánta demostración) está en el encargo. La skill trae solo criterio.

## Cómo llegó hasta aquí

**1. El problema.** Las lecciones eran correctas y se parecían todas. Cada corrección se volvía una regla, las reglas se contradecían y los agentes escribían para cumplirlas. Una persona que recorrió dos módulos se perdió en pantallas llenas de actividades.

**2. Criterio en lugar de casillas.** Se quitaron cuotas y plantillas. La idea central pasó a ser: *¿qué cree hoy el alumno sobre esto, y dónde falla esa creencia a la vista?* Los consejos se escribieron con el caso donde seguirlos a la letra hace daño.

**3. Una sola skill.** Absorbió otra que había sobre lo visual y la rehízo: ya no elige el componente según el tipo de tema, sino según lo que el alumno no logra imaginar. Se sumaron práctica, olvido y rigor.

**4. Primera prueba: «Datos dentro de datos»** (Python, diccionarios anidados). Mejoraron la práctica, el trabajo con errores y el reto final. La teoría no: la primera pantalla pedía una respuesta antes de presentar bien los datos, y después contestaba con un lema, «Python solo busca en lo que tienes en la mano».

**5. La guía de ChatGPT.** El dueño del curso la sintió mucho más cercana a un buen profesor. Al comparar, el defecto estaba en la skill: decía cómo sorprender y casi no decía cómo explicar. De ahí salió la sección «La explicación es el centro, no el relleno entre ejercicios», que reemplazó a otra, y el cierre actual.

**6. Segunda prueba: la misma lección y una de matemáticas** que no estaba en los ejemplos.

- **Datos dentro de datos.** Toda la lección sale ahora de una pregunta, «¿de cuál?». Si la respuesta trae el nombre del cliente y el de la etiqueta, ¿cuál debería dar Python? La misma duda explica después las listas, el `for` y el `if`.
- **Descenso de gradiente.** Antes decía que la derivada «viene escrita; no hace falta saber de dónde sale». Ahora se deduce con dos datos y álgebra de secundaria: al empujar el coeficiente un poco, el cambio en el error tiene dos partes. Una da la dirección; la otra pone tope al tamaño del paso.

## Qué sabemos y qué no

**Comprobado:** las cuentas, los ejercicios y las pantallas de esas dos lecciones, en escritorio y celular.

**Indicios, no pruebas:** los lectores son modelos de IA. Con la lección de gradiente, el lector no pudo seguir el álgebra a partir de la pantalla 6. Se le dieron números antes que letras y en una segunda lectura, ya sin ser a ciegas, pudo rehacer cada renglón. En las dos lecciones resolvió problemas nuevos.

**Sin comprobar:**
- Ningún principiante real ha recorrido estas versiones.
- No sabemos si el escritor abre los archivos de al lado cuando le tocan, o si le basta con `SKILL.md`.
- Son dos lecciones. No sabemos si el criterio aguanta un curso completo, ni otro tipo de materia, como inglés hablado.

## Dónde sospechamos que falla

Son dudas nuestras. Puedes confirmarlas, descartarlas o encontrar otras más importantes.

1. **No dice nada del cansancio ni de cuánto dura una lección.** Con la sección nueva, una pasó de 7 a 10 pantallas y la otra de 8 a 13. A los dos lectores se les hicieron largas.
2. **Puede quedar tensión entre dos partes de `SKILL.md`.** «Correcta no es lo mismo que viva» empuja a que el alumno apueste pronto; «La explicación es el centro» pide preparar el terreno antes. ¿Se lee como un solo criterio o como dos que compiten?
3. **La sección de la explicación se apoya mucho en un solo caso,** el de los diccionarios. Puede enseñar esa lección y no el principio.
4. **`SKILL.md` creció de unas 1,150 a unas 1,900 palabras.** Seguro hay algo que ya no trabaja.
5. **El ejemplo de probabilidad de `SKILL.md` y parte de `rigor.md`** quizá deberían vivir juntos.
6. **`ejemplos.md` puede volverse molde,** aunque diga que no lo es.

## Qué te pedimos

Lee primero `SKILL.md` completa y después los demás. Dinos **qué cambiarías y dónde**, en orden de importancia, con esto en cada cambio:

- **Archivo y sección**, con la frase exacta que cambiarías.
- **Qué hará mal un escritor** que la siga al pie de la letra. Mejor si lo muestras con un tema concreto que no esté en la skill.
- **El texto que la reemplaza**, listo para pegar.
- **Qué quitarías a cambio.** Si algo entra, algo debería salir.
- **Dónde haría daño tu propuesta.** Si no encuentras un caso, sigue buscando: casi siempre lo hay.

Dinos también **qué no debemos tocar** y por qué. Y si crees que ya no hace falta cambiar nada importante, dilo: es una respuesta válida.

**Lo que no ayuda:** una arquitectura nueva, más agentes, listas de comprobación, cuotas («al menos un visual») ni secuencias obligatorias. Ya pasamos por ahí y las lecciones salieron correctas y sin vida.

Distingue lo que compruebas leyendo estos archivos de lo que supones sobre cómo se comporta el agente.

---

Publicado para revisión. Todos los derechos reservados; no incluye las lecciones del curso.
