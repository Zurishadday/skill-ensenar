# Skill `ensenar`

Criterio pedagógico para que Claude Code escriba y revise lecciones de [Bootcamp4work](https://bootcamp4work.com), un bootcamp en línea de datos e IA para Latinoamérica. Sus alumnos empiezan desde cero o cambian de carrera, y muchos estudian en el celular después del trabajo.

**Este repositorio existe para que otra IA (ChatGPT) revise la skill y diga dónde cambiarla.** Si eres tú, empieza por [Qué te pedimos](#qué-te-pedimos).

**¿Ya lo habías revisado?** Lo nuevo está en [`CAMBIOS.md`](CAMBIOS.md), con fecha.

## Los archivos

| Archivo | Palabras | Cuándo lo lee el agente |
|---|---|---|
| [`ensenar/SKILL.md`](ensenar/SKILL.md) | 1,830 | Siempre que escribe o revisa una lección |
| [`ensenar/visual.md`](ensenar/visual.md) | 1,320 | Dibujos, animaciones y experimentos interactivos |
| [`ensenar/rigor.md`](ensenar/rigor.md) | 1,010 | Definiciones, fórmulas, demostraciones, estadística |
| [`ensenar/practica.md`](ensenar/practica.md) | 790 | Ejercicios, juegos, pistas y correctores, o cuando el alumno olvidó algo |

En el proyecto viven en `.claude/skills/ensenar/`. Esta copia es igual, salvo que el nombre del dueño se cambió por «el dueño del curso».

**Esto es un espejo para revisar, no algo que se instale y funcione solo.** Fuera de este repositorio viven las definiciones del escritor, el lector y los revisores; la receta que dice cuándo corre cada uno; el freno que avisa si un texto cambió y nadie lo leyó; el flujo que revisa módulos completos; el validador, y los componentes que nombra la skill (`<AlResponder>`, `<CazaElError>`, `<ParaProfundizar>`). Quien copie solo esta carpeta se lleva el criterio, no la revisión automática.

## Cómo se usa

1. Un **escritor** (un agente de Claude) recibe un encargo de una página: quién es el alumno, qué sabe ya, qué hará después con esto, qué debe poder hacer, **de qué pregunta a qué conclusión tiene que llegar** y qué falló antes. Lleva `SKILL.md` cargada, y sus instrucciones le piden abrir los otros archivos **antes de decidir** la lección.
2. Si hace falta una pieza interactiva que no existe, el escritor la describe (qué descubre el alumno, qué mueve, qué cambia, qué queda fijo, qué lee en cada estado, con qué números se comprueba) y otro agente la programa.
3. La sesión principal corre las celdas, las cuentas y las pruebas de pantalla.
4. Un **lector** independiente recibe solo las capturas que ve el alumno y, al terminar, un problema nuevo. No conoce la skill, el encargo ni las respuestas.
5. El escritor corrige con lo que encontró el lector.

**Lo que no vive en la skill, a propósito.** Lo estricto (exactitud, seguridad, accesibilidad, nada se usa sin haberse enseñado, 220 palabras de prosa por pantalla como máximo) está en las reglas del proyecto y en un validador automático. Lo propio de cada curso (con personajes o directo, cuánta demostración) está en el encargo.

## Cómo llegó hasta aquí

**1. El problema.** Las lecciones eran correctas y se parecían todas. Cada corrección se volvía una regla, las reglas se contradecían y los agentes escribían para cumplirlas.

**2. Criterio en lugar de casillas.** Se quitaron cuotas y plantillas. Los consejos se escribieron con el caso donde seguirlos a la letra hace daño.

**3. Explicar bien.** La skill decía cómo sorprender y casi no decía cómo explicar. De la primera guía de ChatGPT salió la sección «La explicación es el centro».

**4. Experimentar (26 de diciembre de 2026, versión 3).** ChatGPT auditó este repositorio. Esto se hizo con cada punto:

| Propuesta de ChatGPT | Qué se hizo |
|---|---|
| Pedir una predicción solo si el alumno puede defenderla | Adoptada |
| Explicar la conexión entre dos frases cortas | Adoptada, con un ejemplo |
| Localizar la transición que el alumno no podría reconstruir | Adoptada: «El renglón que no podría escribir solo» |
| Separar lo demostrado, lo aproximado y lo que se elige | Adoptada |
| Cambiar «una cosa cambia a la vez» por causa y consecuencias | Adoptada |
| Que gráfica, fórmula, datos y código sean lo mismo, y decir quién calculó | Adoptada |
| Pensar en qué necesita quien vuelve mañana | Adoptada |
| `sum()/len()` no siempre es `mean()` | Adoptada, con el caso que las separa |
| Corregir «copió el 5» y el ejemplo del *present perfect* | El primero se corrigió y se quedó; el segundo salió |
| Pasar la probabilidad a `rigor.md` | Adoptada |
| Reemplazar `SKILL.md` por la versión breve | **No.** Sin casos concretos se quedaba en consejos generales, justo lo que la auditoría critica |
| Reconocer una lista con `type()` | **Cambiada:** a una lista se le pide una posición, no una clave. No hace falta otra función |

Dos cosas que no venían en la auditoría:

- **Los recursos sí llegaban al escritor.** Se revisó el registro de los dos escritores anteriores: habían abierto `visual.md` antes de escribir, y el de matemáticas también `rigor.md`. El hueco estaba en el contenido, que casi no decía cómo diseñar un experimento, y en que el encargo no los animaba a pedir piezas nuevas. Los dos escritores de esta versión abrieron `visual.md`, `rigor.md` y `practica.md` antes de su primera línea.
- **«Explicar, mostrar, dejar que experimente»** es ahora una sección de `SKILL.md`, para cualquier materia. Decide según lo que el alumno no puede hacer todavía en su cabeza, no según el tema.

## Qué cambió después

**Versión 4 (26 de diciembre).** Correcto no es lo mismo que fácil de seguir; la pantalla se mira completa tres veces; la ayuda va junto a la duda; fallar varias veces en lo mismo pide otro camino con datos nuevos.

**Versión 5 (26 de diciembre, la de estos archivos).** Entender y poder seguir el texto son dos juicios aparte. Una pregunta se queda cerca de los datos que usa, sin achicar una consulta larga. Antes de llamar error a una cifra, se comprueba que se compara la misma cantidad. El ejemplo de n − 1 dice qué se estima y con qué supuestos. Fuera de este repositorio, el freno ahora cuenta solo los pasos que el lector recibió completos.

**Dónde está instalada.** La versión 5 vive en un borrador local. Ningún curso publicado la usa todavía.

**Qué se probó de la versión 5.** Cuatro conversaciones nuevas recibieron solo un pedido normal («Mejora el paso 10 de la lección 8.3», «Crea una lección para principiantes…»). Las cuatro cargaron la skill y pidieron una lectura independiente por su cuenta. En una, el freno detuvo una respuesta que cambió después de la última revisión. **No se comprobó** que sepa dejar igual un paso que ya está bien: en las tres mejoras cambió algo, con motivo. Ninguna persona principiante ha recorrido estas versiones.

## Las dos pruebas de la versión 3

Los números de esta sección son históricos: describen las lecciones como estaban entonces. La de gradiente tenía 12 pantallas; la versión que se entregó después tiene 16.

**Descenso de gradiente** (12 pantallas entonces). El alumno mueve el coeficiente antes de ver una fórmula, dibuja la curva con sus propios puntos y encuentra que 2 y 10 dan el mismo error. Ese empate es después la demostración: el mejor paso está a la mitad. Una lupa le enseña el límite. Luego suelta dos bolitas, busca una tasa que llegue de un salto y otra que nunca mejore, y corre en Python la que eligió. Al final arregla un programa que empeora aunque su tasa esté bien.

**El valor p** (11 pantallas), en un curso con personajes y para alumnos sin matemáticas. El alumno vuelve a sortear los grupos con sus manos y ve cuántas veces «gana» uno sin que haya ningún cambio. El nombre «valor p» llega después de haberlo calculado.

## Qué sabemos y qué no

**Comprobado:** las cuentas, los ejercicios, el recorrido completo y la accesibilidad de las dos lecciones, en escritorio y celular. Lo que imprime Python coincide con lo que dibuja la página.

**Indicios, no pruebas.** Un lector de IA por lección, que no conocía el objetivo:

- Los dos contestaron bien cinco problemas nuevos. En gradiente, uno llegó al mejor paso repitiendo el álgebra «y no la fórmula». En valor p, otro describió cómo hacer la prueba con papelitos, sin computadora.
- Los dos dijeron que el experimento central les hizo falta para entender.
- Los dos encontraron fallas. En gradiente, una pantalla con siete símbolos seguidos donde habría abandonado: se partió, y ahora resuelve otro caso con números antes de ver letras. En valor p, nunca se practicaba un valor p bajo: se agregó un caso.
- A los dos se les hizo algo larga.

**Sin comprobar:**
- Ningún principiante real ha recorrido estas versiones, y nadie ha releído los arreglos hechos después de esas lecturas.
- Son pocas lecciones. No sabemos si el criterio aguanta un curso completo, ni una materia como inglés hablado.
- Cada experimento nuevo cuesta programarlo y probarlo. No sabemos cuántas lecciones lo valen.

## Dónde sospechamos que falla

1. **Puede empujar a pedir una pieza nueva cuando una existente bastaba.** Las dos pruebas pidieron una.
2. **La duración.** La skill explica qué cansa, y aun así las dos lecciones quedaron largas.
3. **La carga de símbolos.** El escritor leyó `rigor.md` y puso siete símbolos seguidos en una pantalla. O la skill no lo dice bastante claro, o no hay forma de decirlo sin volverlo una cuota.
4. **Hay pocos ejemplos fuera de Python y datos.** Quien escriba inglés quizá la sienta ajena.
5. **La práctica.** En la última comparación (tres lecciones con la versión anterior y tres con esta, mismo tema, dos evaluadores de IA a ciegas), esta versión salió más clara, y con algo menos de práctica propia del alumno. Se corrigió en las instrucciones del escritor y no se ha vuelto a medir.

**Lo que salió:** `ejemplos.md` (3,040 palabras). Era el archivo más largo y ningún escritor lo abrió.

**Una advertencia si la usas en Claude Code:** en nuestras pruebas, una sesión abierta siguió usando la versión con la que empezó. Después de cambiar la skill o un agente, abre una sesión nueva.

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
