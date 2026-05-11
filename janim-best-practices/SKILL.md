---
name: janim-best-practices
description: |
  Trigger when: (1) User mentions "janim", (2) Code contains `from janim.imports import *`, (3) User runs `janim` CLI commands, (4) Working with Timeline, self.play(), AnimGroup, DataUpdater, Write(), or Janim (ManimLike)-specific patterns.

  Best practices for Janim (an animation lib inspired by manim) - creating smooth animations, built around the core concept of programmatic animation. It supports real-time editing, live preview, and a wide range of additional powerful features. Covers Timeline, Typst, camera frame control, etc. workflow.

  NOT for ManimGL / Manim Community Edition (which uses `manim` / `manimlib` imports and `manim` / `manimgl` CLI).
---

## PRIORITY

⚠ Trust documentation. JAnim have many differences comparing to Manim/ManimGL. Your internal training data regarding manim may not suitable to janim (outdated or hallucinated). Always verify function names, parameters, and syntax against the local docs/ folder before generating code.

Read the relevant documentation using local file search and open tools on the paths above.

## Workflow

### Step 1: Setup the Code Skeleton

```python
from janim.imports import *

class MyAnimation(Timeline): # You can name this class anything
    def construct(self):
        # Your animation logic goes here...
        pass
```

#### Step 2: Define Objects and Properties

- **Initial Setup**: `circle = Circle(color=BLUE, fill_alpha=0.5)`
- **Direct Modification (No Animation)**: `circle.color.set(RED)`

#### Step 3: Choreograph Animations

Use `self.play()` and `self.forward()` to sequence your animations on the timeline.
- **Show instantly**: `self.show(circle)` (Appears on screen without animation)
- **Advance time**: `self.forward(seconds)` (Defaults to 1s)
- **Standard animations**: `self.play(Create(circle), duration=2)` (e.g., `Create`, `Transform`, `Uncreate`)
- **Component transition animations**: Add `.anim` before a component to trigger a smooth tweening/gradient animation.
    - *Example*: `self.play(circle.anim.color.set(GREEN))` (Smoothly fades the color to green)

#### Step 4: Run and Live Preview

- **Basic Preview**:
    ```bash
    janim run <filename.py> <ClassName>
    # Example: janim run learn.py MyAnimation
    ```

#### Step 5: Render and Export Video

- **Export Video**:
    ```bash
    janim write <filename.py> <ClassName>
    ```
    *(By default, videos are saved in the `videos/` folder within your current working directory)*

## Documentation

Please refer to the official JAnim documentation for detailed information. [JAnim Documentation](https://janim.readthedocs.io)

## Quick Transformation Guide from Manim/ManimGL to Janim

Below is a comparison table highlighting the differences and equivalents of key functionalities between Manim and JAnim:

| Functionality | Manim | JAnim | Notes |
| :--- | :--- | :--- | :--- |
| **Object/Item** | `Mobject`, `VMobject` | `Item`, `VItem` | |
| **Advance time** | `self.wait(duration)` | `self.forward(duration)` | |
| **Add object to scene** | `self.add(xxx)` | `self.show(xxx)` | You can also use `xxx.show()` |
| **Rectangle** | `Rectangle` | `Rect` | |
| **Rounded Rectangle** | `RoundedRectangle` | `RoundedRect` | |
| **Surrounding Rectangle** | `SurroundingRectangle` | `SurroundingRect` | |
| **Set VItem stroke width**| `xxx.set_stroke(width=stroke_width)` | `xxx.radius.set(stroke_radius)`| The meaning of stroke width differs, please try it yourself. |
| **Object Animation** | `xxx.animate` | `xxx.anim` | |
| **Item Group** | `VGroup(...)` | `Group(...)` | |
| **Animation Group** | `AnimationGroup` | `AnimGroup` | There are some differences in effects. |
| **Updaters** | `xxx.add_updater` | `DataUpdater`, `GroupUpdater`, etc. | Significant differences in usage. |
| **Move to the edge/corner of the screen** | `to_edge`, `to_corner` | `to_border()` | |

## Simple Examples

### Config Setting

```python
class YourTimeline(Timeline):
    CONFIG = Config(
        fps=120,
        font="Noto Serif CJK SC",
        background_color=Color(PURE_GREEN),
    )

    def construct(self):
        print(Config.get.background_color)
```

### Fundamentals & Typography

```python
from janim.imports import *

class FundamentalsExample(Timeline):
    # Configure global Typst styles for the entire timeline
    # This ensures all Typst text inherits these properties by default
    CONFIG = Config(
        typst_shared_preamble=t_(R'''
            #import "@janim/colors:0.0.0": *
            #show raw: set text(BLUE)
        ''')
    )

    def construct(self):
        # Group multiple distinct shapes together
        # We specify colors and alpha (opacity) upon initialization
        shapes = Group(Circle(color=BLUE), Square(color=GREEN), Star(color=YELLOW))
      
        # Automatically arrange the objects horizontally with a large gap between them
        shapes.points.arrange(RIGHT, buff=LARGE_BUFF)
      
        # Play multiple animations concurrently in a single play() call
        self.play(Create(shapes[0]), SpinInFromNothing(shapes[1]))
      
        # Morph the first shape (Circle) into the third shape (Star)
        self.play(Transform(shapes[0], shapes[2]))
      
        # Fade out all shapes in the group simultaneously
        self.play(FadeOut(shapes))

        # Create a group of text elements demonstrating different formatting engines
        desc = Group(
            # RichText allows inline styling using HTML-like tags for colors and font sizes
            Text('Rich Text: <c BLUE>Colored</c> & <fs 1.5>Large</fs>', format=Text.Format.RichText),
            # TypstText integrates the Typst typesetting system, perfect for inline math
            TypstText('Typst integration with math: $f(x) = x^2$')
        )
        # Arrange the text elements vertically
        desc.points.arrange(DOWN, buff=MED_LARGE_BUFF)
      
        # The Write animation simulates typing out the text characters sequentially
        self.play(Write(desc))
        self.play(FadeOut(desc))

        # Render a standalone, scaled-up mathematical equation using TypstMath
        equation = TypstMath('cos^2 theta + sin^2 theta = 1', scale=3)
      
        # Fade in the equation moving upwards from slightly below its final position
        self.play(FadeIn(equation, UP))
      
        # TypstMath allows you to access specific characters or terms by their string representation
        # Here, we trigger simultaneous color transition animations on different parts of the formula
        self.play(
            equation['cos'].anim.set(color=BLUE),
            equation['sin'].anim.set(color=BLUE),
            # The ellipsis [...] selects all instances of 'theta' in the equation
            equation['theta', ...].anim.set(color=GOLD)
        )
      
        # Pause the timeline for a brief moment before ending
        self.forward()
```

### Math & Transformations

```python
from janim.imports import *

class MathAndTransformExample(Timeline):
    def construct(self):
        # Initialize a 2D coordinate plane. 'faded_line_ratio' adds sub-grid lines
        plane = NumberPlane(faded_line_ratio=1)
      
        # Generate a continuous curve based on a mathematical function mapped to the plane
        sin_graph = plane.get_graph(lambda x: math.sin(x))
      
        # Draw the plane with a slight stagger (lag_ratio) so grid lines appear sequentially
        self.play(Write(plane, lag_ratio=0.05), Write(sin_graph))
        self.forward()

        # Apply a 2x2 transformation matrix to the coordinate plane
        # By including sin_graph.anim() without explicit instructions, it automatically 
        # updates its geometry to match the transforming coordinate system it belongs to
        self.play(
            plane.anim.points.apply_matrix([
                [3, -1],
                [1,  2]
            ]),
            sin_graph.anim(), 
            duration=2
        )
      
        # Clean up the scene
        self.play(FadeOut(plane), FadeOut(sin_graph))

        # Multiply a Typst object by 64 to create a list of 64 identical items
        grid = TypstMath('pi') * 64
      
        # Scale them up and arrange them into an 8x8 grid
        grid.points.scale(1.5).arrange_in_grid(8, 8, buff=0.3)
        self.play(Write(grid))
      
        # Change the color of all items in the grid to blue simultaneously
        # Calling grid(VItem) ensures we target the visual components of the grid
        self.play(grid(VItem).anim.color.set(BLUE))
      
        # Map every point of the objects through a complex function (exponential map)
        # This treats (x, y) coordinates as complex numbers (x + yi)
        self.play(grid.anim.points.apply_complex_fn(np.exp), duration=3)
      
        # Map every point through a custom 3D spatial transformation function
        # Here we distort the x and y coordinates using sine waves based on the other axis
        self.play(
            grid.anim.points.apply_point_fn(
                lambda p: [
                    p[0] + 0.5 * math.sin(p[1]), # New X
                    p[1] + 0.5 * math.sin(p[0]), # New Y
                    p[2]                         # Keep Z intact
                ]
            ),
            duration=3
        )
```

### Updaters & Marked Items

```python
from janim.imports import *

# Create a custom Square class that inherits from MarkedItem
# MarkedItems contain a 'mark' which acts as a trackable anchor point on the object
class MarkedSquare(MarkedItem, Square):
    def __init__(self, side_length: float = 2.0, **kwargs):
        super().__init__(side_length, **kwargs)
        # Set the anchor point relative to the square's geometry (bottom-right quadrant)
        self.mark.set_points([RIGHT * side_length / 4, DOWN * side_length / 4])

class UpdatersAndTrackingExample(Timeline):
    def construct(self):
        # Create two dots and an arrow connecting them
        dot1, dot2 = Dot(LEFT * 3), Dot(RIGHT * 3)
        arrow = Arrow(dot1, dot2, color=YELLOW)
      
        # Instantly show the elements without an intro animation
        self.show(dot1, dot2, arrow)

        # Rotate dot2 around the center of the screen
        # GroupUpdater runs every frame, dynamically recalculating the arrow's start and end points
        # to ensure it always connects dot1 to the moving dot2
        self.play(
            dot2.update.points.rotate(TAU, about_point=ORIGIN),
            GroupUpdater(
                arrow,
                lambda data, p: data.set_start_and_end(
                    dot1.points.box.center,
                    dot2.current().points.box.center
                )
            ),
            duration=2
        )
        self.play(FadeOut(Group(dot1, dot2, arrow)))

        # Initialize elements for the tracking demonstration
        square = MarkedSquare(color=BLUE_E, fill_alpha=0.5)
        tracker_dot = Dot(color=RED)
        brace = Brace(square, UP)
      
        # This function generates dynamic text reflecting the brace's current width
        def text_updater(p: UpdaterParams):
            cmpt = brace.current().points
            return cmpt.create_text(f'W = {cmpt.brace_length:.2f}')

        self.show(square, tracker_dot, brace)
      
        # prepare() registers updaters that run constantly in the background over a duration
        # Here, the brace constantly matches the square's position and width,
        # and the text constantly updates to show the live width measurement.
        self.prepare(
            DataUpdater(brace, lambda data, p: data.points.match(square.current())),
            ItemUpdater(None, text_updater),
            duration=6
        )

        w0 = square.points.box.width
      
        # Execute a complex composite animation where multiple things happen simultaneously:
        # 1. The square rotates continuously
        # 2. The square's width oscillates using a sine wave over the animation's alpha (0 to 1)
        # 3. The red tracker dot constantly updates its position to stay glued to the custom 'mark' 
        #    we defined inside the MarkedSquare class
        self.play(
            square.update.points.rotate(TAU),
            DataUpdater(
                square, 
                lambda data, p: data.points.set_width(w0 + math.sin(p.alpha * TAU))
            ),
            DataUpdater(
                tracker_dot,
                lambda data, p: data.points.set(square.current().mark.get_points())
            ),
            duration=4
        )
```

### Shaders & Visual Effects

```python
from janim.imports import *

class FrameEffectAndShadersExample(Timeline):
    def construct(self):
        # Create a grid of 49 semi-transparent blue squares
        squares = Square(0.5, color=BLUE, fill_alpha=0.3) * 49
        squares.points.arrange_in_grid()

        # Apply a GLSL fragment shader effect to every second square (odd indices)
        # This shader creates a horizontal "glitch" or RGB split effect
        effect = SimpleFrameEffect(
            squares[1::2],
            shader='''
            // v_texcoord represents the current pixel's UV coordinates
            vec2 uv = v_texcoord;
          
            // Calculate a horizontal offset based on a sine wave and the 'time' uniform
            float glitchStrength = sin(time * 5.0) * 0.03;
            vec2 offset = vec2(glitchStrength, 0.0);

            // Sample the red and blue channels slightly offset to the left and right
            // Sample the green and alpha channels from the true coordinate
            float r = texture(fbo, uv + offset).r;
            float g = texture(fbo, uv).g;
            float b = texture(fbo, uv - offset).b;
            float a = texture(fbo, uv).a;

            // Output the final manipulated color
            f_color = vec4(r, g, b, a);
            ''',
            # Declare custom uniforms that will be passed from Python to the GLSL shader
            uniforms=['float time']
        )

        # Schedule the effect to be visible immediately from the start
        self.schedule(0, effect.show)

        # Combine standard spatial animations with shader updates
        self.play(
            # Rotate all squares globally
            Rotate(squares, TAU, duration=5),
          
            # Continuously update the 'time' uniform in the shader using the elapsed time
            # This makes the glitch effect animate rather than staying static
            DataUpdater(
                effect,
                lambda data, p: data.apply_uniforms(time=p.elapsed),
                duration=5
            ),
          
            # Apply an additional physical up-and-down wavy motion to the non-glitching squares
            # become_at_end=False ensures they return to their original baseline when finished
            DataUpdater(
                squares[::2],
                lambda data, p: data.points.shift(UP * math.sin(p.alpha * 4 * PI)),
                become_at_end=False
            )
        )
        self.forward()
```

## Common mistakes to avoid

- DONOT Using LaTeX syntax (DONOT use \time, \begin{...}, or other LaTeX commands). You should use Typst in JAnim.
- `.r` usage: Don't use `.r` at raw item level, and don't forget to use `.r` to get the item if you want return to item level from components level.
- Using xxx.current() to get the current state of an item when applying animations or updaters.
- If some component-level properties (like color) are not existing, you may need to use `xxx.astype(VItem)`. For example,
    ```python
    eg = TypstText("eg eg")
    eg["e", ...].astype(VItem).color.set(RED, opacity=0.5)
    ```
