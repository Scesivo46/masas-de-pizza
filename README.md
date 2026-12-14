# Masas de pizza

App web, pensada para el móvil, para preparar masa de pizza napolitana en casa.

**Abrir la app:** https://scesivo46.github.io/masas-de-pizza/

## Qué hace

- **Masa:** calcula los ingredientes según el formato (bandeja, placa de acero, redonda o a medida) y cuántas vas a hacer.
- **Montaje:** el paso a paso de la masa con las cantidades calculadas y casillas para ir marcando.
- **Reposo:** a partir de la hora a la que quieres comer, te dice cuándo empezar a amasar y cuándo encender el horno.
- **Horno:** guía de horneado con placa de acero Chef Pomodoro (35,6 × 30,5 cm), en bandeja o directa sobre el acero.
- **Ideas:** una pizza napolitana al azar, con su ilustración y sus ingredientes.

## La fórmula

```
Agua (L) = área (cm²) ÷ 5.000
```

Por cada litro de agua: harina 1.500 g, sal 50 g, levadura fresca 2 g, azúcar 20 g y aceite 50 g.

La receta completa está en [RECETA.md](RECETA.md).

## Cómo funciona

Es un único archivo `index.html`, sin dependencias ni proceso de compilación, publicado con GitHub Pages. Las medidas y el progreso se guardan en el navegador (`localStorage`).

Para probarla en local, abre `index.html` en el navegador.

## Créditos

- Receta y fórmula del Número Piennolo: [Eric Ayala Pizzaiolo](https://www.youtube.com/watch?v=_5fyTzvVdns).
- Guía de la placa de acero basada en [Baking Steel](https://bakingsteel.com/blogs/recipes/how-to-use-a-baking-steel-in-a-home-oven) y [King Arthur Baking](https://www.kingarthurbaking.com/blog/2021/10/04/how-to-turn-any-home-oven-into-a-pizza-oven).
