# Rigor

Para cuando hay una definición formal, una fórmula, una demostración o una conclusión estadística.

## Qué se le pide al alumno, exactamente

Cuatro verbos que se confunden, y cada uno pide otra lección: **calcular** (obtener el número), **interpretar** (qué significa aquí y qué no permite concluir), **justificar** (por qué este método y no otro) y **derivar** (llegar a la fórmula desde lo que ya se sabe).

El verbo del objetivo es una hipótesis: compruébalo contra el temario y contra lo que pedirá la siguiente lección. Si después hay que derivar, ni una librería ni una gráfica ni diez ejemplos favorables reemplazan la demostración. Y si el propósito es usar bien una métrica conocida, forzar su derivación es peso muerto.

## El renglón que no podría escribir solo

En casi todo desarrollo hay un renglón donde se decide algo, y los demás son trámite. Encuéntralo: elegir el denominador, completar el cuadrado, pasar de «me salió tres veces» a «siempre». Ahí va el tiempo. El trámite se recorre rápido. El que más se salta es el paso del ejemplo al caso general: «con n datos pasa igual» necesita decir qué hace que pase igual.

Antes de ese renglón, el alumno sabe qué pregunta permite contestar. En él, qué se mantiene fijo, qué varía y qué permite concluir. «Es fácil ver que» suele estar parado justo encima.

Un caso: el punto más bajo de x² − 6x. «Se escribe como (x − 3)² − 9; ábrelo y verás que es igual» es correcto y no enseña a encontrarlo. ¿Por qué 3? Porque al abrir (x − a)² aparece −2ax, y lo que tienes es −6x. ¿Por qué −9? Porque ese cuadrado trae un 9 que no estaba. **Comprobar no es descubrir:** si ese renglón todavía no estuviera escrito, ¿el alumno sabría qué poner? A veces la mejor respuesta es otro camino, que salga de algo que él ya midió.

## Lo que no se afloja

**La definición.** Precisa, aunque llegue después de la intuición. «Más o menos el centro» sirve para entrar; para salir hace falta saber cuál centro.

**Cada símbolo, con su significado y no solo con su nombre.** Un número del ejemplo, su unidad, su índice. Y antes de decir que una cifra está mal, comprueba que estás comparando la misma cantidad, transformación y unidad: dos medidas pueden ordenar igual los casos y devolver números distintos. Leer la notación en voz alta ayuda la primera vez, y no basta: se puede recitar un intervalo de confianza completo sin saber qué cambiaría al tomar otra muestra.

**Qué tipo de afirmación es.** Una definición, una igualdad que vale siempre, una aproximación, algo que se observó en unos datos y una **decisión** de quien diseñó el método se ven iguales en el papel. En el descenso de gradiente, hacia dónde bajar se demuestra; con qué tasa, se elige. Se dice cuál es cuál.

**Lo que se observó, lo que se sospecha y lo que se sabe.** Tres mediciones que suben de cinco en cinco son una pista. «Seguirá así» es una conjetura. La razón que la vuelve general dice qué no dependió del caso: en esa cuenta nunca entró el valor de `w`. El alumno tiene que poder distinguir en cuál de las tres va.

**Los supuestos, donde se usan y con el caso que los rompe.** La probabilidad de dos cosas juntas es el producto, *si son independientes*. Dos volados: 0.5 × 0.5 = 0.25, bien. Dos ases seguidos de una baraja de 52: a ciegas, (4/52)² ≈ 0.59 %. Pero al salir el primero queda un as menos y una carta menos: 4/52 × 3/51 ≈ 0.45 %. La fórmula no estaba mal; el supuesto no se cumplía.

**Para qué se hace una operación, no solo cuándo se puede.** Se normaliza un vector cuando la pregunta es hacia dónde apunta y la magnitud estorba. Que dos vectores tengan largos distintos no lo decide: a veces el largo es justo lo que importa.

**Los bordes.** Cero datos, uno solo, todos iguales, un denominador que puede ser cero (el coseno no existe para un vector de puros ceros).

## El puente

A la notación se llega desde algo que el alumno ya contó con sus manos, y cada término señala a algo que ya vio.

Una prueba detecta la enfermedad en 90 de cada 100 enfermos y da falsa alarma en 10 de cada 100 sanos. La tiene 1 de cada 100 personas. Sales positivo: ¿qué tan probable es que la tengas? Quien escribe el teorema de Bayes y sustituye obtiene 8.3 % como truco de magia: muchos esperaban cerca de 90 %, y nadie les mostró dónde se torcieron.

Con mil personas se ve. 10 enfermas, y 9 dan positivo. 990 sanas, y 99 dan positivo. De 108 positivos, 9 están enfermos. El alumno lo cuenta y encuentra su error: confundía «de los enfermos, cuántos dan positivo» con «de los positivos, cuántos están enfermos». Cambió el grupo entre el que se divide.

Y la fórmula no se quita. Llega después, con cada término señalando a un grupo que ya contó: 0.9 × 0.01 son los 9 de cada mil; 0.1 × 0.99, los 99. **Lo difícil se conserva; lo que se construye es el camino.**

## Explorar y demostrar

Mover un control enseña qué pasa y hace sospechar una regla. No la demuestra. Las dos cosas se necesitan en ese orden o en el otro: a veces conviene que el alumno encuentre la regla con las manos y luego vea por qué tenía que ser esa; otras, que la deduzca y después vaya a buscarle el límite. Diseña el experimento junto con el argumento (`visual.md`), con los mismos números, para que el renglón decisivo sea algo que ya vio moverse.

Cada ejemplo se comprueba a mano y con código. Si falta un prerrequisito, el puente se construye donde duele, o se avisa que es un hueco del temario. Y al revisar una pieza que alguien acortó, di **qué razonamiento exacto se perdió**: «quedó más fácil» no dice si quedó completa.
