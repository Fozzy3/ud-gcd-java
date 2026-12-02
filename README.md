<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="GCD Calculator Java: The GCD and its linear combination for 2 to 4 numbers"></p>

A Java desktop app that finds the greatest common divisor (GCD, *MCD* in Spanish) of two, three or four integers and writes it as a linear combination of the inputs. It was made in February 2021 as coursework at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Lets you pick 2, 3 or 4 numbers from a main window.
- Lists the successive divisions of Euclid's algorithm.
- Solves each remainder from those equations.
- Substitutes back to express the GCD as a linear combination of the numbers.
- Accepts digits only and refuses a zero input.

## Stack

Java 8 · Swing · NetBeans (Ant build)

## Run it

Untested since 2021.

```bash
cd maximocomundivisora
java -jar maxcomdivi.jar   # jar committed in the repo
ant run                    # or build and run with the NetBeans Ant script
```

## Structure

```
maximocomundivisora/
  src/maximocomdiv/
    panprincipal.java   main window and menu
    pan1.java           GCD of 2 numbers
    pan2.java           GCD of 3 numbers
    pan3.java           GCD of 4 numbers
  src/imagenes/         logos used by the UI
  maxcomdivi.jar        packaged app
  build.xml, nbproject/ NetBeans project files
```

## Credits

Carlos Mora.
