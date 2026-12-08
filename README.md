# Fractal explorer (Java, Swing)

A desktop fractal explorer written in Java with Swing, made with Romain Champlon in the second year of my computer science degree (IUT de Bordeaux).

**Blog article:** [A java program to explore fractals](https://spoogetti.github.io/spageti-hugo-blog/posts/2021/4-april/a-java-program-to-explore-fractals/): the context of the project and how it was built.

![Mandelbrot set](docs/mandelbrot.png)

## Features

- Three fractals: the Mandelbrot set, Newton's fractal and the Pythagoras tree
- MVC architecture (models, views, controllers) with custom Swing components
- Complex numbers implemented from scratch in float, double and BigDecimal precision, with JUnit tests

| Newton's fractal | Pythagoras tree |
|---|---|
| ![Newton's fractal](docs/newton.png) | ![Pythagoras tree](docs/pythagoras.png) |

## Run it

Open the project in IntelliJ IDEA with JDK 16 or later and run `project/Main.java`. Swing ships with the JDK, so there is nothing else to install.
