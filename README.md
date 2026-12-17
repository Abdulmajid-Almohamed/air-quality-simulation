# Air Quality Simulation

A Java application that simulates pollution on a map. Cars, buses, bikes, planes and woodland each have their own behaviour. The project was built in a university group to practise object-oriented programming and GUI interaction.

## How it works

Select an element and place it on the map, then advance the simulation one step at a time.

- Cars and buses choose a new direction each step and add pollution.
- Bikes move without adding pollution.
- Planes move five cells at a time in a fixed direction and add pollution.
- Woodland stays in place and reduces pollution in its cell.

Each step moves the elements, removes those that leave the grid and spreads pollution by averaging each cell with its available horizontal and vertical neighbours. Land-based elements are checked against the map before placement and movement.

The element classes share an abstract base class and implement their own movement and image methods. The GUI and map resources come from a course support library.

## Built with

Java, inheritance, polymorphism, Swing-based course tools and a grid-based simulation.

## Setup

Use JDK 21 or later. You also need the course library `assignment1-v1.jar`, which provides the `se.mau.DA343A.VT25.assignment1` classes and map images. It is not included in this repository.

Put your copy of that JAR in a local `lib/` folder. From the project root on macOS or Linux:

```bash
mkdir -p out
javac --release 21 -cp 'lib/*' -d out src/Main.java src/elements/*.java src/view/*.java
java -cp 'out:lib/*' Main
```

On Windows, use `java -cp "out;lib/*" Main` to launch it.

## Project structure

```text
src/Main.java        Starts the application
src/elements/        Element types, movement and pollution behaviour
src/view/Definition.java
                     Placement, simulation steps and GUI updates
```

## Checks and limitations

The complete source compiles with JDK 23 targeting Java 21 and the original course JAR. The GUI has not been retested during this check, and there are no automated simulation tests in the repository.

This is a simple teaching model. Its pollution values and spreading rules have not been validated against real air-quality measurements. Movement uses random directions, so runs can produce different results.

Source and dependency details are in [CREDITS.md](CREDITS.md).
