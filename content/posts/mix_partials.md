---
title: 'why mix partials are the same'
date: 2026-12-04T16:25:16Z
draft: true
---

in this article i'll try to answer why $\frac{\partial^{2} f}{\partial x \partial y}$ 
is same as $\frac{\partial^{2} f}{\partial y \partial x}$,

okay first what are measuring let's dial back to $\frac{\partial f}{\partial x}$
what are we asking here? well we are asking what will happen to $f(x, y)$ if 
we move in x-direction exclusively

look at the example below

{{<wanim>}}

from manim import *
class Mix1(InteractiveThreeDScene):
    def blueprint(self):
        axes = ThreeDAxes(
            x_range=(-3, 3, 1),
            y_range=(-3, 3, 1),
            z_range=(-1, 27, 3),
            x_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": RED,
            },
            y_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": GREEN,
            },
            z_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": BLUE,
            },
        )

        def eq(x, y):
            return x**2 + y**2 + x*y

        def px_eq(x, y):
            return 2*x + y

        def py_eq(x, y):
            return 2*y + x

        def zx_line(y, color=RED, opacity=1):
            return ParametricFunction(
                lambda t: axes.c2p(t, y, eq(t, y)),
                t_range=(-3, 3),
                color=color,
                stroke_opacity=opacity,
            )

        def yz_line(x, color=GREEN, opacity=1):
            return ParametricFunction(
                lambda t: axes.c2p(x, t, eq(x, t)),
                t_range=(-3, 3),
                color=color,
                stroke_opacity=opacity,
            )

        zx_lines = [
            zx_line(y, opacity=0.4)
            for y in range(-2, 2)
        ]

        yz_lines = [
            yz_line(x, opacity=0.4)
            for x in range(-2, 2)
        ]

        surface = Surface(
            lambda x, y: axes.c2p(x, y, eq(x, y)),
            u_range=(-3, 3),
            v_range=(-3, 3),
            resolution=(20, 20),
            checkerboard_colors=[TEAL],
            fill_opacity=0.2,
            stroke_width=0,
        )

        self.add(axes, surface, *zx_lines, *yz_lines)

        dx, dy = 0.3, 0.3

        x_slider = Slider(
            start=[-4, -3, 0],
            end=[-1, -3, 0],
            value_range=(-2, 2),
            init_value=0.5,
            color=RED,
        )

        y_slider = Slider(
            start=[1, -3, 0],
            end=[4, -3, 0],
            value_range=(-2, 2),
            init_value=0.5,
            color=GREEN,
        )

        self.add_fixed_in_frame_mobjects(x_slider, y_slider)

        def get_x_slope():
            x = x_slider.get_value()
            y = y_slider.get_value()

            return Line(
                axes.c2p(
                    x - dx, y,
                    eq(x, y) - dx * px_eq(x, y),
                ),
                axes.c2p(
                    x + dx, y,
                    eq(x, y) + dx * px_eq(x, y),
                ),
                color=YELLOW,
            )

        def get_y_slope():
            x = x_slider.get_value()
            y = y_slider.get_value()

            return Line(
                axes.c2p(
                    x, y - dy,
                    eq(x, y) - dy * py_eq(x, y),
                ),
                axes.c2p(
                    x, y + dy,
                    eq(x, y) + dy * py_eq(x, y),
                ),
                color=PURPLE,
            )

        x_slope = get_x_slope()
        y_slope = get_y_slope()

        x_slope.add_reaction(
            lambda m: m.become(get_x_slope())
        )

        y_slope.add_reaction(
            lambda m: m.become(get_y_slope())
        )

        def get_zx_line():
            return zx_line(y_slider.get_value())

        def get_yz_line():
            return yz_line(x_slider.get_value())

        zx_line_indicator = get_zx_line()
        yz_line_indicator = get_yz_line()

        zx_line_indicator.add_reaction(
            lambda m: m.become(get_zx_line())
        )

        yz_line_indicator.add_reaction(
            lambda m: m.become(get_yz_line())
        )

        self.add(
            zx_line_indicator,
            yz_line_indicator,
            x_slope,
            y_slope,
        )

        px_value = DecimalNumber(
            px_eq(0, 0),
            num_decimal_places=3,
        ).set_color(YELLOW).scale(0.6).to_corner(UR)

        py_value = DecimalNumber(
            py_eq(0, 0),
            num_decimal_places=3,
        ).set_color(PURPLE).scale(0.6).next_to(
            px_value, DOWN, aligned_edge=RIGHT
        )

        px_value.add_reaction(
            lambda m: m.set_value(
                px_eq(x_slider.get_value(), y_slider.get_value())
            )
        )

        py_value.add_reaction(
            lambda m: m.set_value(
                py_eq(x_slider.get_value(), y_slider.get_value())
            )
        )

        self.add_fixed_in_frame_mobjects(px_value, py_value)
		
        self.set_camera_orientation(
            phi=70 * DEGREES,
            theta=-35 * DEGREES,
            gamma=0,
        )

{{</wanim>}}

you can move sliders red-slider controls $x$ green controls $y$
and on top-right you can see the values of the partials, initially
they $1.5$ which means with slope if you move one unit in that direction
your height $f(x, y)$ should increase by $1.5$ that's all, okay done
playing then what is 

$$
\frac{\partial^{2} f}{\partial y \partial x}
$$

well it simply means what will happen to slope $\frac{\partial f}{\partial x}$
as y changes because remember that $\frac{\partial f}{\partial x} = g(x, y)$
$g$ is nothing special it's there just to emphasise, that it is function of $x$ and $y$
which automatically means that you move in $y$ and it will change
for example let's say that $f_x=2$ and $f_{yx}=1$ it simply means that
if you move in $y$ direction $1$ unit forward $f_x$ should increase by $1$
and become $f_x=2 + 1=3$, look at the example below


{{<wanim>}}

from manim import *
class Mix1(InteractiveThreeDScene):
    def blueprint(self):
        axes = ThreeDAxes(
            x_range=(-3, 3, 1),
            y_range=(-3, 3, 1),
            z_range=(-1, 27, 3),
            x_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": RED,
            },
            y_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": GREEN,
            },
            z_axis_config={
                "include_ticks": False,
                "include_tip": True,
                "color": BLUE,
            },
        )

        def eq(x, y):
            return x**2 + y**2 + x*y

        def px_eq(x, y):
            return 2*x + y

        def py_eq(x, y):
            return 2*y + x

        def zx_line(y, color=RED, opacity=1):
            return ParametricFunction(
                lambda t: axes.c2p(t, y, eq(t, y)),
                t_range=(-3, 3),
                color=color,
                stroke_opacity=opacity,
            )

        def yz_line(x, color=GREEN, opacity=1):
            return ParametricFunction(
                lambda t: axes.c2p(x, t, eq(x, t)),
                t_range=(-3, 3),
                color=color,
                stroke_opacity=opacity,
            )

        zx_lines = [
            zx_line(y, opacity=0.4)
            for y in range(-2, 2)
        ]

        yz_lines = [
            yz_line(x, opacity=0.4)
            for x in range(-2, 2)
        ]

        surface = Surface(
            lambda x, y: axes.c2p(x, y, eq(x, y)),
            u_range=(-3, 3),
            v_range=(-3, 3),
            resolution=(20, 20),
            checkerboard_colors=[TEAL],
            fill_opacity=0.2,
            stroke_width=0,
        )

        self.add(axes, surface, *zx_lines, *yz_lines)

        posx = 1.5
        dx, dy = 0.3, 0.3

        y_slider = Slider(
            start=[-2, -3, 0],
            end=[2, -3, 0],
            value_range=(-2, 2),
            init_value=0,
            color=GREEN,
        )

        self.add_fixed_in_frame_mobjects(y_slider)

        def get_x_slope():
            y = y_slider.get_value()

            return Line(
                axes.c2p(
                    posx - dx, y,
                    eq(posx, y) - dx * px_eq(posx, y),
                ),
                axes.c2p(
                    posx + dx, y,
                    eq(posx, y) + dx * px_eq(posx, y),
                ),
                color=YELLOW,
            )

        def get_y_slope():
            y = y_slider.get_value()

            return Line(
                axes.c2p(
                    posx, y - dy,
                    eq(posx, y) - dy * py_eq(posx, y),
                ),
                axes.c2p(
                    posx, y + dy,
                    eq(posx, y) + dy * py_eq(posx, y),
                ),
                color=PURPLE,
            )

        x_slope = get_x_slope()
        y_slope = get_y_slope()

        x_slope.add_reaction(
            lambda m: m.become(get_x_slope())
        )

        y_slope.add_reaction(
            lambda m: m.become(get_y_slope())
        )

        zx_line_indicator = zx_line(y_slider.get_value())
        yz_line_indicator = yz_line(posx)

        zx_line_indicator.add_reaction(
            lambda m: m.become(zx_line(y_slider.get_value()))
        )

        self.add(
            zx_line_indicator,
            yz_line_indicator,
            x_slope,
            y_slope,
        )

        px_value = DecimalNumber(
            px_eq(posx, 0),
            num_decimal_places=3,
        ).set_color(YELLOW).scale(0.6).to_corner(UR)

        py_value = DecimalNumber(
            py_eq(posx, 0),
            num_decimal_places=3,
        ).set_color(PURPLE).scale(0.6).next_to(
            px_value, DOWN, aligned_edge=RIGHT
        )

        px_value.add_reaction(
            lambda m: m.set_value(
                px_eq(posx, y_slider.get_value())
            )
        )

        py_value.add_reaction(
            lambda m: m.set_value(
                py_eq(posx, y_slider.get_value())
            )
        )

        self.add_fixed_in_frame_mobjects(px_value, py_value)

        graph_axes = Axes(
            x_range=(-2, 2, 1),
            y_range=(-5, 5, 1),
            x_length=4,
            y_length=4,
            axis_config={
                "include_ticks": True,
                "include_tip": True,
            },
        ).scale(0.75).to_corner(DL)

        slope_length = 1.5

        def get_graph_slope():
            slope = px_eq(posx, y_slider.get_value())

            return Line(
                graph_axes.c2p(
                    -slope_length,
                    -slope * slope_length,
                ),
                graph_axes.c2p(
                    slope_length,
                    slope * slope_length,
                ),
                color=YELLOW,
                stroke_width=5,
            )

        graph_slope = get_graph_slope()

        graph_slope.add_reaction(
            lambda m: m.become(get_graph_slope())
        )

        self.add_fixed_in_frame_mobjects(
            graph_axes,
            graph_slope,
        )

        self.set_camera_orientation(
            phi=70 * DEGREES,
            theta=-90 * DEGREES,
            gamma=0,
        )

{{</wanim>}}

by now you should be convinsed that $f_x$ will change if we vary $y$
okay now we know what we are measuring, *how the slope itself changes as we move in the other direction??*
and we can answer that easly, now the problem is why

$$
\frac{\partial^{2} f}{\partial y \partial x} = \frac{\partial^{2} f}{\partial x \partial y}
$$

because they are different questions 

$$\frac{\partial^{2} f}{\partial y \partial x}$$

means what will happen to **slope** in $x$ direction as we move in $y$ direction

$$\frac{\partial^{2} f}{\partial x \partial y}$$

means what will happen to **slope** in $y$ direction as we move in $x$ direction

for my simple brain they don't screem that they are the same, 
maybe if we put them in the same plot next to each other we might be able 
to see it, before we do that let's play with some numbers so you get feeling
of the meaning let's say we have equation

$$
F(x, y) = 2x^{2} + y^{2} + 3xy
$$

$$
\frac{\partial f}{\partial x} = 4x + 3y, \quad \frac{\partial f}{\partial y} = 2y + 3x
$$

let's pick random point say $(1, 1)$

$$
\frac{\partial f}{\partial x} = 7, \quad \frac{\partial f}{\partial y} = 5
$$

so at this point $(1, 1)$ 

if we move in $x$ direction for $1$ unit $F(x, y)$
should increase by $7$

if we move in $y$ direction for $1$ unit $F(x, y)$
should increase by $5$

let's look at the mixed partial 

$$
\frac{\partial^{2} f}{\partial y \partial x} = 3, \quad \frac{\partial^{2} f}{\partial x \partial y} = 3
$$

they are the same, and I don't have clear intuation why, that is the goal
but for now we put the numbers just to get the fealing
this values of $3$

just means move by $1$ and slope should change by $3$

i.e

$$
\frac{\partial f}{\partial x} = 8, \quad \frac{\partial f}{\partial y} = 6
$$

### NOTE
keep in mind i'm using big numbers like step of $1$ just to make the numbers
easy to reason about but in realilty we are talking about infitesimal numbers $dx, dy$

okay by this point you have to have clear understaind of what this mix partial
reprsent, before we move on why they are the same that is what this artical is about

okay now let's put them in one plot maybe just maybe we could see something


<!-- {{<wanim>}} -->
<!-- from manim import * -->
<!-- {{</wanim>}} -->
