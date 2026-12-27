# Ver y experimentar

Para cuando hay algo que el alumno no logra imaginar con palabras: cómo se construye un visual o un experimento que enseñe, en cualquier materia, y con qué piezas del portal.

## Muerto y vivo

**Un proceso.** Muerto: cuatro cajas con flechas, «Texto → Tokenizador → Modelo → Respuesta». Es un índice con forma de diagrama. Vivo: una frase concreta entra por la izquierda y en cada caja se ve **cómo quedó** al salir.

**Algo que cambia.** Un `for` que suma `[3, 5, 2]`. Muerto: el código, y debajo «total vale 10». Vivo: vuelta por vuelta, con el renglón que corre marcado y dos casillas, `x` y `total`, que cambian a la vista: 3 y 3; luego 5 y 8.

**Una relación.** Cinco pedidos: 10, 10, 10, 10 y 90. Muerto: barras con una raya que dice «media = 26». Vivo: cinco puntos en una recta con dos marcas, media (26) y mediana (10). ¿Cuál se mueve si llevo el 90 hasta 200? La media salta a 48. La mediana no se entera.

En los tres, el vivo muestra **el dato y no su nombre**.

## Quieto, en movimiento o en sus manos

Un dibujo quieto muestra dónde está cada cosa y a qué corresponde. Es lo más barato y casi siempre alcanza. El movimiento muestra **el paso de un estado al siguiente**, y sirve si el alumno lo avanza a su ritmo. El video sirve para ver usarse una herramienta real, o para un mecanismo que gana con alguien que lo cuenta (`videos/LEEME.md`). El experimento contesta «¿y si…?»: vale cuando hay algo que averiguar.

Y nada, cuando una frase lo dice.

## Diseñar un experimento

**Empieza por lo que tendría que descubrir,** escrito como una frase que él pudiera decir al terminar: «me pasé del fondo y aun así mejoré». Si no puedes escribirla, todavía no hay experimento; hay un juguete con controles.

**Separa tres cosas.** Lo que él mueve, lo que responde y lo que se queda quieto. Que se note cuál es la causa. Las consecuencias que necesita comparar cambian juntas: al mover un precio de venta, esconder el margen «para no distraer» esconde la lección. Las que no necesita, no aparecen; un tablero con veinte indicadores tampoco enseña. Y lo que no se mueve también dice algo: la mediana que no se entera, los minutos que no cambian el tope.

**Deja que se equivoque ahí.** El rango del control incluye la zona donde la intuición falla: la tasa que se escapa, la muestra demasiado chica, la fecha que rompe el filtro. Un simulador que solo muestra casos buenos confirma lo que ya creía.

**Dale con qué comparar.** Casi nada se entiende desde un solo estado. Guarda el intento anterior como huella, permite fijar uno y mover otro, o arranca los dos desde el mismo lugar. Si lo difícil es cómo se combinan dos causas, que pueda mover las dos.

**Que el dato no cambie de identidad.** Cuando conviven la tabla, la gráfica, la fórmula y el código, son cuatro vistas de lo mismo: los mismos números, el mismo nombre y el mismo color. La fórmula se enseña también con sus valores puestos, para que se vea qué número entró en cada letra. Se redondea al mostrar, no al calcular.

**Di quién calculó.** Lo que dibuja la página es un cálculo de la página. «Python dice» se reserva para lo que Python corrió: si el alumno cambió el código y no lo ha ejecutado, el resultado de antes se ve como de antes; si truena, no se borra lo último que funcionó.

**Después, recógelo.** El experimento deja al alumno con algo visto y sin explicar. El párrafo que sigue parte de eso que acaba de ver, con sus números, y dice por qué. Sin ese párrafo hubo una experiencia; con él, una lección. Y lo que necesita más adelante no puede vivir solo dentro del simulador: quien lo salte tiene que poder seguir.

## Que se pueda usar

En celular, el control y lo que cambia se ven a la vez, sin subir y bajar. Funciona con teclado, dice su estado en texto (no solo con la gráfica), se puede reiniciar y respeta a quien pidió menos movimiento. Si dos curvas se confunden en una pantalla chica, se amplía la zona o se escribe la diferencia. Un cambio de escala se avisa: si el eje se acomoda solo, el alumno cree que nada se movió.

## La pantalla completa, tres veces

Mírala **al llegar, al usarla y al terminar**, a lo ancho de un celular. Al llegar, el texto, el valor con el que abre el control, la gráfica, la tabla y el código cuentan el mismo caso. Al usarla, se ve qué cambió sin perder la instrucción. Al terminar, lo que aparece explica lo que él acaba de ver, y reiniciar regresa al caso del que habla el texto. La pregunta queda junto a los datos que necesita: si al deslizar se pierde un dato necesario, acércalo o recupéralo junto a la pregunta, sin achicar la letra ni borrar lo que el alumno llevaba. En una consulta larga, deslizar es natural.

El espacio, un subtítulo, una tabla o una cuenta aparte sirven para que se distinga qué mirar ahora. Si ya se distingue, sobran.

## Cómo se dibuja

Primero lo conocido (su tabla, su renglón) y encima lo nuevo. La etiqueta va pegada a lo que nombra. Lo que no interviene en esta decisión se atenúa. Un concepto, un color en el texto, el dibujo y el código (`src/components/colores-concepto.ts`: azul, morado y naranja, con `<Termino>`); verde y rojo son solo acierto y error, y el color nunca va solo.

Detenerse a preguntar ayuda cuando el alumno ya tiene razones para anticipar lo que sigue; interrumpe cuando lo que importa es ver el recorrido completo.

El visual es andamio. Al final conecta con lo que queda cuando ya no esté: el renglón de código, la fórmula, la decisión. Una analogía dice además **dónde deja de servir**.

## Cómo saber que enseñó

Pregunta algo que el visual **no traía escrito**. ¿Y si el que cambia es uno de los 10? ¿Y con otros datos? Si solo repite lo que vio, miró. Si contesta el caso nuevo, se llevó el mecanismo.

Lo arruinan la respuesta a la vista antes de la pregunta (va en `<AlResponder>`), las cifras inventadas que parecen medidas, ganar moviendo el control hasta que algo se ponga verde, y que sea bonito y ya.

## Con qué, en el portal

Ya decidido qué necesita ver o mover, busca antes de crear (`docs/componentes.md`: solo la entrada del que uses, y confirma ahí lo que de verdad hace).

| El alumno no logra imaginar… | Pieza |
|---|---|
| el orden de un proceso | `<Diagrama>`, que se revela paso a paso |
| a qué se parece esto que no conoce | `<AnalogiaMapeada>`: cada parte con su concepto |
| qué es cada parte de una imagen | `<ImagenAnotada>` |
| qué se mueve cuando cambia una causa | `<CausaEfecto>`, con cifras medidas |
| qué pasa al mover un valor poco a poco | `<PerillaConDibujo>`, `<RayaDelUmbral>`, `<PerillaDeMetricas>` |
| qué va a salir (y cree saberlo) | `<PredicePrimero>`, `<SubeOBaja>` |
| de dónde salió un número que ya vio | `<ParaProfundizar ayuda titulo="¿De dónde sale el 5?">`, junto al número |
| qué hace este código al correr | `<CodigoPython>`, `<ConsultaSQL>` |

Esta tabla es lo que ya existe, no el límite, y vale en cualquier materia. Si ninguna contesta la pregunta, no recortes la idea para que quepa ni la dejes para después: **inventa la pieza que falta,** sea una simulación, una animación por pasos o dos escenarios que se comparan. Descríbela para que alguien la programe sin preguntarte: qué descubre el alumno, qué mueve y con qué rango, qué cambia, qué queda fijo, cómo se ve al abrir, cómo compara, qué texto exacto lee en cada estado y con qué números se comprueba. Una pieza nueva se registra en `componentes-mdx.ts` (y en `COMPONENTES_INTERACTIVOS` si cuenta como práctica) y en `docs/componentes.md`.
