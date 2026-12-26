# Hacerlo visible

Para cuando hay algo que el alumno no logra imaginar con palabras: cómo se construye un visual que enseñe y con qué piezas del portal.

## Muerto y vivo

**Un proceso.** Muerto: cuatro cajas con flechas, «Texto → Tokenizador → Modelo → Respuesta». Es un índice con forma de diagrama. Vivo: una frase concreta entra por la izquierda y en cada caja se ve **cómo quedó** al salir.

**Algo que cambia.** Este código suma una lista:

```python
total = 0
for x in [3, 5, 2]:
    total = total + x
```

Muerto: el código, y debajo «total vale 10». Lo difícil, que `total` se va llenando, pasó a escondidas. Vivo: vuelta por vuelta, con el renglón que corre marcado y dos casillas, `x` y `total`, que cambian a la vista: 3 y 3; luego 5 y 8. Antes de la tercera se detiene: ¿cuánto va a valer `total`?

**Una relación.** Cinco pedidos: 10, 10, 10, 10 y 90. Muerto: barras con una raya que dice «media = 26». Vivo: cinco puntos en una recta con dos marcas, media (26) y mediana (10), y una pregunta antes de tocar: si llevo el 90 hasta 200, ¿cuál marca se mueve? La media salta a 48. La mediana no se entera.

En los tres, el vivo muestra **el dato y no su nombre**, y deja una pregunta abierta antes de contestar.

## Quieto, en movimiento o en sus manos

Un dibujo quieto muestra un estado: dónde está cada cosa y a qué corresponde. Es lo más barato, se lee bien en celular y casi siempre alcanza.

El movimiento hace una sola cosa que el dibujo no puede: mostrar **el paso de un estado al siguiente**, justo lo que un principiante no sabe imaginar en un ciclo o en una cuenta que se acumula. Explica cuando lo que se mueve es la idea y distrae cuando se mueve otra cosa. Y sirve si el alumno lo avanza a su paso; a ritmo fijo, la mitad se queda atrás.

El video es movimiento con voz y ritmo ajeno: vale para ver usarse una herramienta real antes de tocarla, o un mecanismo que gana con alguien que lo cuenta (`videos/LEEME.md`).

El simulador pone el cambio en sus manos. Vale cuando hay algo que averiguar; sin esa pregunta, se recorre a clics y no deja nada.

Y nada, cuando una frase lo dice. No decide cuántas piezas lleva la pantalla: decide si, sin el visual, el alumno tendría que imaginar algo que todavía no puede.

## Cómo se arma

**Primero, lo conocido:** su tabla, su renglón de código. Lo nuevo aparece encima.

**Una cosa cambia a la vez,** queda marcada, y lo demás se apaga. La etiqueta va pegada a lo que nombra, no en una leyenda.

**Por partes.** Primero A → B; cuando se entiende, se suma C. El diagrama completo es el final.

**La pausa.** Justo antes del paso que importa, se detiene y pregunta. Sin ninguna, es una película.

**Un concepto, un color,** el mismo en el texto, el dibujo y el código (`src/components/colores-concepto.ts`: azul, morado y naranja, con `<Termino>`). Verde y rojo son solo acierto y error, y el color nunca va solo.

**La retirada.** El visual es andamio. Su último cuadro conecta con lo que queda cuando ya no esté: el renglón de código o la fórmula, con los mismos nombres y colores. Una analogía dice además **dónde deja de servir**; si no, el alumno se lleva también lo que era falso.

## Cómo saber que enseñó

Pregunta algo que el visual **no traía escrito**. Después del `for`: ¿y con `[3, 5, 2, 4]`? Después de los puntos: ¿y si el que cambia es uno de los 10? Si solo repite lo que vio, miró. Si contesta el caso nuevo, se llevó el mecanismo.

## Qué lo arruina

La respuesta a la vista antes de la pregunta, en el dibujo, un rótulo o el video (lo que contesta va en `<AlResponder>`). Cifras inventadas que parecen medidas. Que solo funcione con movimiento, con color o en pantalla grande. Y que sea bonito: si al quitarlo el alumno entiende igual, sobraba.

## Con qué, en el portal

Ya decidido qué necesita ver, busca antes de crear (`docs/componentes.md`: solo la entrada del que uses).

| El alumno no logra imaginar… | Pieza |
|---|---|
| el orden de un proceso | `<Diagrama>`, que se revela paso a paso |
| a qué se parece esto que no conoce | `<AnalogiaMapeada>`: cada parte con su concepto |
| qué es cada parte de una imagen | `<ImagenAnotada>` |
| qué se mueve cuando cambia una causa | `<CausaEfecto>`, con cifras medidas |
| qué pasa al mover un valor poco a poco | `<PerillaConDibujo>`, `<RayaDelUmbral>`, `<PerillaDeMetricas>` |
| qué va a salir (y cree saberlo) | `<PredicePrimero>`, `<SubeOBaja>` |
| qué hace este código al correr | `<CodigoPython>` |

Si ninguna sirve, se extiende una. Una nueva se registra en `componentes-mdx.ts` (y en `COMPONENTES_INTERACTIVOS` si cuenta como práctica) y en `docs/componentes.md`.
