# Animator

Animator draws olympiad geometry diagrams from short programs and plays each
construction step by step. You write the figure in a small Gleam-like language,
and the canvas redraws as you type. A slider moves a point through the figure,
so you can watch a theorem hold for every position.

**Try it at [puntre.github.io/Animator](https://puntre.github.io/Animator/).**

![IMO 2021 Problem 3: BC, EF, and O1O2 meet at S](docs/imo_2021_p3.png)

## What you can do

- **Write a figure with exact constructions.** Built-ins such as `circumcircle`,
  `foot`, `intersect`, and `meet_again` work the way olympiad solutions are
  written. Constructed points keep exact decimal coordinates, so a point that
  belongs on a line or circle stays on it, even in a 40-point diagram.
- **Animate the solution.** Each step of a construction appears in order: the
  triangle, then the circles, then the point where three lines meet.
- **Explore with the slider.** The Shape slider passes a number from 0 to 100 to
  your program. Tie it to a point, and the whole figure moves with it.
- **Style the figure.** Dots, labels, circles, arcs, colors, and dashed lines.
- **Keep your drawings.** The drawing menu saves each one in your browser.
- **See errors as you type.** A broken program shows the error and its line, and
  the last drawing that worked stays on the canvas until you fix it.

## Examples

The drawing menu includes these figures:

| Drawing | What it shows |
|---|---|
| `simson_line` | The feet of the perpendiculars from P stay on one line as the slider moves P around the circumcircle. |
| `nine_point_circle` | The circle through the side midpoints, the feet of the altitudes, and the midpoints from the orthocenter to the vertices. |
| `euler_dense` | 21 labeled points: the Euler line, the nine-point circle, and the reflections of the orthocenter that land on the circumcircle. |
| `imo_2008_p1` | An animated solution to IMO 2008 Problem 1, using radical axes. |
| `imo_2021_p3` | IMO 2021 Problem 3, built from a solution diagram and ending on the concurrency. |

![The Simson line](docs/simson_line.png)

## A first program

Every drawing defines `draw`, which takes the slider's value and returns a list
of paths. This is the `simson_line` example:

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  let big = Circle(Point(0, 0), 300)
  let a = on_circle(big, 215)
  let b = on_circle(big, 325)
  let c = on_circle(big, 95)
  let circ = circumcircle(a, b, c)
  let t = 20 + shape_slider * 3
  let p = on_circle(circ, t)
  let d = foot(p, b, c)
  let e = foot(p, c, a)
  let f = foot(p, a, b)
  steps(
    [
      list.flatten([
        polygon([a, b, c]),
        mark(a, "A", 215),
        mark(b, "B", 325),
        mark(c, "C", 95),
      ]),
      [Styled(circ, "blue", False)],
      mark(p, "P", t),
      [
        Styled(Line(p, d), "gray", True),
        Styled(Line(p, e), "gray", True),
        Styled(Line(p, f), "gray", True),
      ],
      list.flatten([mark(d, "D", 30), mark(e, "E", 155), mark(f, "F", 270)]),
      [Styled(Line(d, e), "red", False), Styled(Line(e, f), "red", False)],
    ],
    10,
  )
}
```

`steps` gives each group of shapes its own moment in the animation, and `mark`
puts a dot and a label on a point.

## Reference

The canvas is 1000 units wide, with (0, 0) at the center and y growing downward.
Angles are in degrees, counterclockwise on the screen from the positive x
direction, so 90 degrees points up. Times are in tenths of a second.

You can write only whole numbers. Constructions return decimals, and arithmetic
accepts any mix of the two.

### Shapes

| Shape | Draws |
|---|---|
| `Point(x, y)` | A position. It isn't drawn by itself. |
| `Line(start, end)` | A segment. |
| `Circle(center, radius)` | A circle, traced counterclockwise from angle 0. |
| `Arc(circle, from, to)` | Part of a circle, counterclockwise when `to` is greater than `from` and clockwise when it's less. |
| `Dot(at)` | A filled marker, 10 units across. |
| `Label(at, text)` | Text 28 units tall, centered on `at`. |
| `Styled(shape, color, dashed)` | Another shape in a color, optionally dashed. A color is red, orange, yellow, green, blue, purple, gray, white, or a hex code such as `"#7aa2f7"`. |
| `Path(shape, start, end, thickness)` | A shape, drawn in from time `start` to time `end`. |

### Constructions

| Built-in | Returns |
|---|---|
| `midpoint(a, b)` | The midpoint of `a` and `b`. |
| `dist(a, b)` | The distance from `a` to `b`. |
| `foot(p, a, b)` | The foot of the perpendicular from `p` to line `ab`. |
| `reflect(p, a, b)` | The reflection of `p` over line `ab`. |
| `rotate(p, center, degrees)` | `p` turned counterclockwise about `center`. |
| `intersect(a, b, c, d)` | The point where line `ab` meets line `cd`. |
| `circumcircle(a, b, c)` | The circle through the three points. Its `.center` is the circumcenter. |
| `incircle(a, b, c)` | The incircle. Its `.center` is the incenter. |
| `orthocenter(a, b, c)` | The point where the altitudes meet. |
| `on_circle(circle, degrees)` | The point of the circle at that angle. |
| `circle_line(circle, a, b)` | The points where line `ab` meets the circle, from `a` toward `b`: a list of 0, 1, or 2. |
| `meet_again(circle, a, b)` | The second point where line `ab` meets the circle, the one farther from `a`. |
| `circle_circle(c1, c2)` | The points where two circles meet: a list of 0, 1, or 2. |

A line that misses a circle by less than 0.001 units counts as tangent. A
degenerate input, such as parallel lines in `intersect`, stops the drawing with
an error on its line.

### Figures

| Built-in | Returns |
|---|---|
| `polygon(points)` | The lines around the points in order, closing the loop. |
| `mark(p, text, degrees)` | A dot at `p` and a label 22 units away in that direction. |
| `steps(groups, duration)` | Paths that draw group i from time i × duration to (i + 1) × duration. |

`let [x, y] = circle_circle(c1, c2)` takes both points of a list at once. The
language also has `case`, `fn`, recursion, `|>`, and `list.map`, `list.filter`,
`list.append`, `list.length`, and `list.flatten`. The Built-ins panel in the app
lists everything.

## Run it locally

This repository holds the built app. Serve the folder with any static file
server, then open the address it prints:

```sh
python3 -m http.server 8000
```

Opening `index.html` directly from disk doesn't work, because browsers block
JavaScript modules loaded from `file://` addresses.

The code editor loads CodeMirror from a CDN, so it needs an internet connection.

## About

Animator started as a project for CS 61A at UC Berkeley in Fall 2026. The geometry
extension is my addition: the constructions, exact decimal points, shapes,
styles, and the olympiad examples. The source code isn't published here,
because it's coursework.
