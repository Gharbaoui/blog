---
title: 'min/max in multi variable calc'
date: 2024-09-10T16:50:23Z
draft: false
---

well i was playing around with some multivariable functions, 
and sometimes i found myself needing to find a minimum value

i did "learn" how to do it but as time went by i found myself needing it again
and i'm a big fan of intuition, i don't just want to apply some magic spell and boom, get the answer
i want to understand why those equations (the "magic spells") actually make sense

so i decided to work it out myself, so that next time i encounter them, i'll just go visit my blog and hopefully get my intuation back

but before we jump into multivariable functions, let's start with a single variable
how would you find the minimum or maximum of an equation?

well, luckily, with a single variable, it's not that hard
take a look at the picture below

![](/min_max/1.png)


{{<wanim>}}
from manim import *

class Interactive(InteractiveScene):
    def blueprint(self):

        axes = Axes(
            axis_config={
                'include_ticks': False,
            },
            x_axis_config={
                'color': RED,
            },
            y_axis_config={
                'color': GREEN,
            }
        )

        def eq(x):
            return x**3 - 3*x

        def derivative(x):
            return 3*x**2 - 3

        g = axes.plot(eq, color=YELLOW)

        dx = 0.4

        slider = Slider(
            start=axes.c2p(-4, 3),
            end=axes.c2p(-1, 3),
            init_value=0,
            value_range=(-2, 2),
            color=BLUE,
        )

        def get_tangent():
            x = slider.get_value()

            return Line(
                stroke_width=10,
                start=axes.c2p(
                    x - dx,
                    eq(x) - derivative(x) * dx
                ),
                end=axes.c2p(
                    x + dx,
                    eq(x) + derivative(x) * dx
                ),
                color=BLUE,
            )

        tangent_line = get_tangent()

        tangent_line.add_reaction(
            lambda m: m.become(get_tangent())
        )

        self.add(axes, g, tangent_line, slider)
{{</wanim>}}

notice something? the minimum and maximum happen when `f' = 0`. is that a coincidence?

well, no! it actually makes sense. let's assume that a minimum or maximum can occur even when `f' != 0`.

![](/min_max/4.png)

look at the yellow point. since `f' != 0`, 
it means that moving slightly to the right or left will change the height of `f`
in this case, moving to the right gets us a higher value, so it cannot be a maximum
and it cannot be a minimum either, because we can simply move a little to the left and get a lower value

the same reasoning applies to the red point, just in the opposite direction

so it does make sense that a minimum or maximum cannot occur when `f' != 0`

but does that mean that whenever `f' = 0`, we automatically have a minimum or maximum?

well, let's figure that out using intuition too. what does `f' = 0` actually mean?

it means that, at that particular point, 
moving slightly to the right or left doesn't change the height *to the first-order approximation*
in other words, the slope is flat. so it could be a minimum or a maximum, but which one? how can we tell?

![](/min_max/2.png)

as you can see, a maximum happens when `f'` is positive before $x_0$ and becomes negative after $x_0$

what does that tell us? well, it means that `f'` is getting smaller as we move through $x_0$ 
and what tells us how `f'` is changing? that's right, `f''`!

in this case, `f'' < 0`.

so the combination `f' = 0` and `f'' < 0` gives us a local maximum.

we can use exactly the same reasoning for a minimum, just in the opposite direction.

![](/min_max/3.png)

but what about when `f''=0`  look at the picture below

![](/min_max/5.png)

btw given  $ f(x) = x^{3} $ and $ g(x) = 1 + x^{4} $, it means that $f''(x) = 6x$  and $g''(x) = 12x^{2}$,
which as you can see at $x_0$ they will be zero and there's case where it's min hint (green graph) and
sometimes it's not min and not max hence (yellow graph), so we need to investigate more,

well what does $f''(x_0) = 0$ mean?

![](/min_max/6.png)

as you can see it says hey if you move slightly like $dx$ from $x_0$ slop should not change (orange, yellow) segments,
so does that mean that $f'$ is going to stay constant forever well no as you can see from the picture if we
move far enough say $\Delta x$ we see that $f'$ will eventially start changing, so what is going on why $f''=0$
says hey this is going to stay constant but it's not well actually $f''=0$ it does not say that in absolute terms
it says that hey locally there will be no change not far in the future $\Delta x$ as you see in the pic above.

so what can we do let's look at the pic below

![](/min_max/7_1.png)

if we have $\frac{d^{2}y}{dx^{2}} = 0$ we can not answer the question of how $\frac{dy}{dx}$ will change and in effect
we can not answer the question of whether it's max or not, but hold one look at the orange part (x>0 and y>0),
we see that $\frac{d^{2}y}{dx^{2}}$ will be greater than zero which in effect means that $\frac{dy}{dx}$ will be increasing
which will cause $f(x)$ to increase so definitly not max, but it could min, well look at the next pic

![](/min_max/8_1.png)

well do the same as before we see that $\frac{d^{2}y}{dx^{2}}$ will be less than zero if we move a bit left green area (x<0 and y<0),
which in turn says $\frac{dy}{dx}$ that it should decrease which says that $f(x)$ should decrease so defnitly not min,
so if it seems that if $\frac{d^{2}y}{dx^{2}}$ changes sign around the criticl point it's neither max nor min

NOTE REMEBER THAT WE ARE TALKING ONLY WHEN $\frac{dy}{dx}=0$,

okay let's do one final example graph below is interactive so you could experiment to see the ideas in action
click switch will change color of the small dot to allow to track as you change other's via blue slider below

{{<wanim>}}
from manim import *

class MinMax(InteractiveScene):
    def blueprint(self):
        axes = Axes(
            axis_config= {
                'include_ticks':False,
                'stroke_opacity':.3,
            },
            x_axis_config = {
                'color':RED,
            },
            y_axis_config = {
                'color':GREEN,
            }
        )

        def eq(x):
            return x**4/10 + 1

        def first_derivative(x):
            return (4*x**3)/10

        def second_derivative(x):
            return (3*4*x**2)/10

        def third_derivative(x):
            return (2*3*4*x)/10

        def fourth_derivative(x):
            return (2*3*4)/10

        p = axes.plot(
            lambda x: eq(x),
            x_range=(-2, 2),
            color=GREEN_E,
        )

        eq_switch = Switch(False)
        eq1_switch = Switch(False)
        eq2_switch = Switch(False)
        eq3_switch = Switch(False)
        eq4_switch = Switch(False)

        legend = VGroup()
        legend.add(
            VGroup(MathTex(
                r"f(x) = \frac{x^{4}}{10} + 1",
                color=GREEN,
            ), eq_switch).arrange(LEFT, buf=.3)
        )
        legend.add(
            VGroup(MathTex(
                r"\frac{df}{dx} = \frac{4x^{3}}{10}",
                color=YELLOW,
            ), eq1_switch).arrange(LEFT, buff=.3)
        )
        legend.add(
            VGroup(MathTex(
                r"\frac{d^{2}f}{dx^{2}} = \frac{12x^{2}}{10}",
                color=PINK,
            ),eq2_switch).arrange(LEFT, buff=.3)
        )
        legend.add(
            VGroup(MathTex(
                r"\frac{d^{3}f}{dx^{3}} = \frac{24x}{10}",
                color=PURPLE,
            ), eq3_switch).arrange(LEFT, buff=.3)
        )
        legend.add(
            VGroup(MathTex(
                r"\frac{d^{4}x}{dx^{4}} = \frac{24}{10}",
                color=WHITE,
            ), eq4_switch).arrange(LEFT,buff=.3)
        )

        legend.arrange(DOWN, buff=0.1)

        pd1 = axes.plot(
            lambda x: first_derivative(x),
            x_range=(-2, 2),
            stroke_width=1,
            color=YELLOW,
        )
        pd2 = axes.plot(
            lambda x: second_derivative(x),
            x_range=(-2, 2),
            stroke_width=1,
            color=PINK,
        )
        pd3 = axes.plot(
            lambda x: third_derivative(x),
            x_range=(-2, 2),
            stroke_width=1,
            color=PURPLE,
        )
        pd4 = axes.plot(
            lambda x: fourth_derivative(x),
            x_range=(-2, 2),
            stroke_width=1,
            color=WHITE,
        )

        xs = Slider(
            start=axes.c2p(-1, -1),
            end=axes.c2p(1, -1),
            value_range=(-1, 1),
            init_value=0,
            color=BLUE,
        )

        d = Dot().set_color(GREEN).scale(.3)
        d.add_reaction(lambda m: m.set_radius().set_color(RED if eq_switch.get_value() else GREEN).move_to(axes.c2p(xs.get_value(), eq(xs.get_value()))))

        d1 = Dot().set_color(YELLOW).scale(.3)
        d1.add_reaction(lambda m: m.set_color(RED if eq1_switch.get_value() else GREEN).move_to(axes.c2p(xs.get_value(), first_derivative(xs.get_value()))))

        d2 = Dot().set_color(PINK).scale(.3)
        d2.add_reaction(lambda m: m.set_color(RED if eq2_switch.get_value() else PINK).move_to(axes.c2p(xs.get_value(), second_derivative(xs.get_value()))))

        d3 = Dot().set_color(PURPLE).scale(.3)
        d3.add_reaction(lambda m: m.set_color(RED if eq3_switch.get_value() else PURPLE).move_to(axes.c2p(xs.get_value(), third_derivative(xs.get_value()))))

        d4 = Dot().set_color(WHITE).scale(.3)
        d4.add_reaction(lambda m: m.set_color(RED if eq4_switch.get_value() else WHITE).move_to(axes.c2p(xs.get_value(), fourth_derivative(xs.get_value()))))

        graph = VGroup(axes, p, pd1, pd2, pd3, pd4, xs, d, d1, d2, d3, d4)
        graph.scale(2.1, about_point=axes.c2p(0, 1))
        self.add(graph)

        legend.move_to(axes.c2p(-2.8, 1))

        # legend.scale()
        self.add(legend)

{{</wanim>}}

$$
\frac{d^{4}f}{dx^{4}} = \frac{24}{10} >0 \qquad \frac{d^{3}f}{dx^{3}} = 0
$$


the fourth derivative tells us that if  we move slightly to the **right**,
the third derivative goes up (becomes positive)

and if we move slightly to the **left**, the third derivative goes down (becomes negative)

now we have 


$$
\frac{d^{3}f}{dx^{3}} > 0 \quad when \quad x > 0
$$

and

$$
\frac{d^{3}f}{dx^{3}} < 0 \quad when \quad x < 0
$$

well what does this mean??

well, $\frac{d^{3}f}{dx^{3}} > 0 \quad when \quad x > 0$ 

this means that $\frac{d^{2}f}{dx^{2}}$ increases as we move to the **right**
remember that $\frac{d^{2}f}{dx^{2}} = 0$, so increasing means that it becomes positive

and when $\frac{d^{3}f}{dx^{3}} < 0 \quad when \quad x < 0$ 

this means that $\frac{d^{2}f}{dx^{2}}$ decreases as we move to the **right** 
but remember, we're on the left side of **zero**, so moving away from zero
means moving the left!

therefore $\frac{d^{2}f}{dx^{2}}$ actually increases as we move away from zero, becoming positive

so second derivative is positive on both sides just means that it's **MIN**.

well, the moral of the story is that if $\frac{d^{2}f}{dx^{2}} = 0$, you can always move on to the third derivative, then the fourth,
and so on, okey, where were we? Oh, right, multivariable functions

### multi variable part

okay let's pick some sample functions just for demos, you can use your mouse to interacte with them, on down-left corner you can press '>' to go the next

{{<wanim>}}

from manim import *


class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for s in segs:
            start, end = s

            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape
		

class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for s in segs:
            start, end = s

            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape
		
		

class MinMax(InteractiveThreeDScene):

    def blueprint(self):
        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        def eq(x, y):
            return -(x**2 + y**2) + 3

        surface = Surface(
            lambda x, y: axes.c2p(x, y, eq(x, y)),
            u_range=(-2, 2),
            v_range=(-2, 2),
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=1,
            stroke_width=0,
        )

        surface.set_fill(BLUE, opacity=1)

        label = (
            Tex(r"f(x) = 3 - x^{2} - y^{2}")
            .set_color(BLUE)
            .to_edge(UL)
        )

        self.add(surface)
        self.add_fixed_in_frame_mobjects(label)

    def construct(self):
        pass

class MinMax_2(InteractiveThreeDScene):

    def blueprint(self):
        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        def eq(x, y):
            return x**2 - (y**2)/2 + 1

        surface = Surface(
            lambda x, y: axes.c2p(x, y, eq(x, y)),
            u_range=(-2, 2),
            v_range=(-2, 2),
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=1,
            stroke_width=0,
        )

        surface.set_fill(RED, opacity=1)

        label = (
            Tex(r"f(x) = 1 + x^{2} - \frac{y^{2}}{2}")
            .set_color(RED)
            .to_edge(UL)
        )

        self.add(surface)
        self.add_fixed_in_frame_mobjects(label)

    def construct(self):
        pass
{{</wanim>}}


usually in multivariable function the trick is think of one dimention at time for example how does `z` changes as i move in x and keep `y` constant
that's it but it's not helpful when it comes to min/max question does it, well let's think of what we've established, before we noticed that the function
is min or max when slop is zero i.e horizontal 

{{<wanim>}}

from manim import *


class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            fill_opacity=0.3,
            checkerboard_colors=False,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for s in segs:
            start, end = s

            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape




import numpy as np
from manim import *


class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    # ManimGL-compatible parametric surface wrapper

    def get_parametric_surface(
        self,
        func,
        color=BLUE_E,
        opacity=0.9,
        **kwargs
    ):
        return Surface(
            lambda u, v: self.c2p(*func(u, v)),
            fill_color=color,
            checkerboard_colors=False,
            fill_opacity=opacity,
            **kwargs
        )

    # ManimGL-compatible parametric curve wrapper

    def get_parametric_curve(
        self,
        func,
        t_range=(0, 1),
        color=YELLOW,
        **kwargs
    ):
        return ParametricFunction(
            lambda t: self.c2p(*func(t)),
            t_range=t_range,
            color=color,
            **kwargs
        )

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for start, end in segs:
            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape

class MinMax(InteractiveThreeDScene):

    def blueprint(self):

        self.set_camera_orientation(
            phi=65 * DEGREES,
            theta=-45 * DEGREES,
            gamma=0,
        )

        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        # Original function

        def eq(x, y):
            return (x**3) / 10 - 2*x + x*(y**2) / 4

        # Partial derivatives

        def px_eq(x, y):
            return (3/10)*(x**2) - 2 + (y**2)/4

        def py_eq(x, y):
            return (x*y)/2

        # Surface

        toggle_surface = Switch(False)

        surface = axes.get_parametric_surface(
            lambda x, y: [x, y, eq(x, y)],
            u_range=(-5, 5),
            v_range=(-2, 2),
            color=RED_E,
            opacity=0.15,
            resolution=(48, 32),
            stroke_width=0,
        )

        surface.add_reaction(
            lambda m: m.set_opacity(0.5)
            if toggle_surface.get_value()
            else m.set_opacity(0.1)
        )

        self.add(surface)

        # Cross-section curves

        def get_zx_curve(y, color=YELLOW):
            return axes.get_parametric_curve(
                lambda x: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.05),
                color=color,
                stroke_opacity=0.5,
            )

        def get_yz_curve(x, color=YELLOW):
            return axes.get_parametric_curve(
                lambda y: [x, y, eq(x, y)],
                t_range=(-2, 2, 0.05),
                color=color,
                stroke_opacity=0.3,
            )

        zx_lines = [
            get_zx_curve(y * 0.25)
            for y in range(-6, 7)
        ]

        yz_lines = [
            get_yz_curve(x * 0.25, color=PURPLE)
            for x in range(-20, 21)
        ]

        lines = VGroup(*zx_lines, *yz_lines)

        lines.add_reaction(
            lambda m: m.set_stroke(opacity=0.5)
            if toggle_surface.get_value()
            else m.set_stroke(opacity=0.1)
        )

        self.add(lines)

        # Sliders

        x_slider = Slider(
            start=[-4.5, -3.2, 0],
            end=[-0.5, -3.2, 0],
            value_range=(-5, 5),
            init_value=-2,
            color=YELLOW,
        )

        y_slider = Slider(
            start=[1, -3.2, 0],
            end=[5, -3.2, 0],
            value_range=(-2, 2),
            init_value=-1.5,
            color=PURPLE,
        )

        x_label = MathTex("x", color=YELLOW).scale(0.8)
        y_label = MathTex("y", color=PURPLE).scale(0.8)

        x_label.next_to(x_slider, LEFT, buff=0.2)
        y_label.next_to(y_slider, LEFT, buff=0.2)

        self.add_fixed_in_frame_mobjects(
            x_slider,
            y_slider,
            x_label,
            y_label,
        )

        # Tangent lines

        dx = 0.25
        dy = 0.25

        x0 = x_slider.get_value()
        y0 = y_slider.get_value()
        z0 = eq(x0, y0)

        px_slope = Line(
            start=axes.c2p(
                x0 - dx,
                y0,
                z0 - dx * px_eq(x0, y0),
            ),
            end=axes.c2p(
                x0 + dx,
                y0,
                z0 + dx * px_eq(x0, y0),
            ),
            color=YELLOW,
        )

        py_slope = Line(
            start=axes.c2p(
                x0,
                y0 - dy,
                z0 - dy * py_eq(x0, y0),
            ),
            end=axes.c2p(
                x0,
                y0 + dy,
                z0 + dy * py_eq(x0, y0),
            ),
            color=PURPLE,
        )

        self.add(px_slope, py_slope)

        def update_px(m):
            x = x_slider.get_value()
            y = y_slider.get_value()
            z = eq(x, y)
            slope = px_eq(x, y)

            m.put_start_and_end_on(
                axes.c2p(x - dx, y, z - dx * slope),
                axes.c2p(x + dx, y, z + dx * slope),
            )

        def update_py(m):
            x = x_slider.get_value()
            y = y_slider.get_value()
            z = eq(x, y)
            slope = py_eq(x, y)

            m.put_start_and_end_on(
                axes.c2p(x, y - dy, z - dy * slope),
                axes.c2p(x, y + dy, z + dy * slope),
            )

        px_slope.add_reaction(update_px)
        py_slope.add_reaction(update_py)

        # Partial derivative equations

        px_formula = MathTex(
            r"\frac{\partial f}{\partial x}",
            "=",
            r"\frac{3x^2}{10}-2+\frac{y^2}{4}",
            color=YELLOW,
        )

        py_formula = MathTex(
            r"\frac{\partial f}{\partial y}",
            "=",
            r"\frac{xy}{2}",
            color=PURPLE,
        )

        formulas = VGroup(
            px_formula,
            py_formula,
            toggle_surface,
        ).arrange(
            DOWN,
            aligned_edge=LEFT,
            buff=0.25,
        ).scale(0.65)

        formulas.to_corner(UL, buff=0.3)

        self.add_fixed_in_frame_mobjects(formulas)

        # Standalone derivative values

        px_value = DecimalNumber(
            px_eq(x0, y0),
            num_decimal_places=3,
            color=YELLOW,
        ).scale(0.8)

        py_value = DecimalNumber(
            py_eq(x0, y0),
            num_decimal_places=3,
            color=PURPLE,
        ).scale(0.8)

        px_value.to_corner(UR, buff=0.5)
        py_value.next_to(
            px_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        px_value.add_reaction(
            lambda m: m.set_value(
                px_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        py_value.add_reaction(
            lambda m: m.set_value(
                py_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        self.add_fixed_in_frame_mobjects(
            px_value,
            py_value,
        )

    def construct(self):
        pass
		
		

class MinMax_2(InteractiveThreeDScene):

    def blueprint(self):

        self.set_camera_orientation(
            phi=65 * DEGREES,
            theta=-45 * DEGREES,
            gamma=0,
        )

        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        # Original function

        def eq(x, y):
            return x**2 / 4 - y**2 / 8

        # Partial derivatives

        def px_eq(x, y):
            return x / 2

        def py_eq(x, y):
            return -y / 4

        # Surface

        toggle_surface = Switch(False)

        surface = axes.get_parametric_surface(
            lambda x, y: [x, y, eq(x, y)],
            u_range=(-5, 5),
            v_range=(-5, 5),
            color=GREEN_E,
            opacity=0.15,
            resolution=(48, 48),
            stroke_width=0,
        )

        surface.add_reaction(
            lambda m: m.set_opacity(0.5)
            if toggle_surface.get_value()
            else m.set_opacity(0.1)
        )

        self.add(surface)

        # Cross-section curves

        def get_zx_curve(y, color=YELLOW):
            return axes.get_parametric_curve(
                lambda x: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.05),
                color=color,
                stroke_opacity=0.5,
            )

        def get_yz_curve(x, color=YELLOW):
            return axes.get_parametric_curve(
                lambda y: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.05),
                color=color,
                stroke_opacity=0.3,
            )

        zx_lines = [
            get_zx_curve(y * 0.5)
            for y in range(-10, 11)
        ]

        yz_lines = [
            get_yz_curve(x * 0.5, color=PURPLE)
            for x in range(-10, 11)
        ]

        lines = VGroup(*zx_lines, *yz_lines)

        lines.add_reaction(
            lambda m: m.set_stroke(opacity=0.5)
            if toggle_surface.get_value()
            else m.set_stroke(opacity=0.1)
        )

        self.add(lines)

        # Sliders

        x_slider = Slider(
            start=[-4.5, -3.2, 0],
            end=[-0.5, -3.2, 0],
            value_range=(-5, 5),
            init_value=0,
            color=YELLOW,
        )

        y_slider = Slider(
            start=[1, -3.2, 0],
            end=[5, -3.2, 0],
            value_range=(-5, 5),
            init_value=0,
            color=PURPLE,
        )

        x_label = MathTex("x", color=YELLOW).scale(0.8)
        y_label = MathTex("y", color=PURPLE).scale(0.8)

        x_label.next_to(x_slider, LEFT, buff=0.2)
        y_label.next_to(y_slider, LEFT, buff=0.2)

        self.add_fixed_in_frame_mobjects(
            x_slider,
            y_slider,
            x_label,
            y_label,
        )

        # Tangent lines

        dx = 0.25
        dy = 0.25

        x0 = x_slider.get_value()
        y0 = y_slider.get_value()
        z0 = eq(x0, y0)

        px_slope = Line(
            start=axes.c2p(
                x0 - dx,
                y0,
                z0 - dx * px_eq(x0, y0),
            ),
            end=axes.c2p(
                x0 + dx,
                y0,
                z0 + dx * px_eq(x0, y0),
            ),
            color=YELLOW,
        )

        py_slope = Line(
            start=axes.c2p(
                x0,
                y0 - dy,
                z0 - dy * py_eq(x0, y0),
            ),
            end=axes.c2p(
                x0,
                y0 + dy,
                z0 + dy * py_eq(x0, y0),
            ),
            color=PURPLE,
        )

        self.add(px_slope, py_slope)

        def update_px(m):
            x = x_slider.get_value()
            y = y_slider.get_value()
            z = eq(x, y)
            slope = px_eq(x, y)

            m.put_start_and_end_on(
                axes.c2p(x - dx, y, z - dx * slope),
                axes.c2p(x + dx, y, z + dx * slope),
            )

        def update_py(m):
            x = x_slider.get_value()
            y = y_slider.get_value()
            z = eq(x, y)
            slope = py_eq(x, y)

            m.put_start_and_end_on(
                axes.c2p(x, y - dy, z - dy * slope),
                axes.c2p(x, y + dy, z + dy * slope),
            )

        px_slope.add_reaction(update_px)
        py_slope.add_reaction(update_py)

        # Partial derivative equations

        px_formula = MathTex(
            r"\frac{\partial f}{\partial x}",
            "=",
            r"\frac{x}{2}",
            color=YELLOW,
        )

        py_formula = MathTex(
            r"\frac{\partial f}{\partial y}",
            "=",
            r"-\frac{y}{4}",
            color=PURPLE,
        )

        formulas = VGroup(
            px_formula,
            py_formula,
            toggle_surface,
        ).arrange(
            DOWN,
            aligned_edge=LEFT,
            buff=0.25,
        ).scale(0.65)

        formulas.to_corner(UL, buff=0.3)

        self.add_fixed_in_frame_mobjects(formulas)

        # Standalone derivative values

        px_value = DecimalNumber(
            px_eq(x0, y0),
            num_decimal_places=3,
            color=YELLOW,
        ).scale(0.8)

        py_value = DecimalNumber(
            py_eq(x0, y0),
            num_decimal_places=3,
            color=PURPLE,
        ).scale(0.8)

        px_value.to_corner(UR, buff=0.5)

        py_value.next_to(
            px_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        px_value.add_reaction(
            lambda m: m.set_value(
                px_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        py_value.add_reaction(
            lambda m: m.set_value(
                py_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        self.add_fixed_in_frame_mobjects(
            px_value,
            py_value,
        )

    def construct(self):
        pass


{{</wanim>}}

use the sliders and your mouse to find a good viewing angle, and play with the scene for a bit, btw navigate to second surface using down-left arrow,
notice something? a minimum or maximum can only happen at a point where both $\frac{\partial f}{\partial x} = 0$ and $\frac{\partial f}{\partial y} = 0$,
but here's the intersting part as you can see in the second surface(green) **this condition is not sufficient**, up to this point it should be obvious
to you why it makes sense that we need $\frac{\partial f}{\partial x} = 0$ and $\frac{\partial f}{\partial y} = 0$, because anyone of them is not
zero it means it's still going up or down, does not matter, because if **up** it means it can not be a max, if **down** it means can not be a min, and i could
just move in opposite direction to go where i want

both partial derivatives are zero, and yet this point is neither a minumum or maximum, WHY??
so in our example(green surface) moving along x-axis would increase the function so it can not be **MAX**,
in the same point if we move along y-axis it would decrease so it can not be **MIN**, 
as you can see it can not be MIN or MAX. and notice something here: compared to single-variable functions, where we were asking
whether a critical point is minimum or maximum, we now have another possibility: **neither** this is called *saddle* point BTW

but maybe, just maybe, we can go a little further
we already know that both partial derivatives are zero, but that alone doesn't tell us whether we're at a minimum, maximum, or saddle point
so let's look at something else: the second partial derivatives

remember what we learned in single-variable functions if: $\dot{f}=0$ and $\ddot{f}>0$, we have minimum why? because the slope is increasing, i.e $\dot{f}>0$
which in turn mean that the function $f$ will start to increase i.e it was min, we can use the same idea here, but now 
we have two directions to investigate, let's look at the green surface again

$$
\frac{\partial^2 f}{\partial x^2}>0
\qquad\text{and}\qquad
\frac{\partial^2 f}{\partial y^2}<0
$$

remember, both first partials derivatives are zero at our crictical point

now, the positive second partial derivative tells us that the slope along the x-direction is increasing, since the slope
was zero at our critical point, moving away from it along the x-axis will increase the function's value,

on the other hand, the negative second partial derivative tells us that the slope along the y-direction is decreasing, 
since the slope was was also zero there, moving away from the critical point along the y-axis will decrease the function's value

well, by now it should be clear why this point is neither a minimum or maximum

if we move along the x-axis, the function increases, so this point cannot be a maximum

if we move along the y-axis, the function decreases, so this point cannot be a minimum

and there we have it! we've found a way to use second derivatives to understand why this critical point is neither a minimum nor a maximum.

---

this is progress not the one you might be hoping for but progress nevertheless, okay we could use
second partial derivative to rule out min or max, now let's talk about the other one (red surface)
we can see something there that the max happen when

$$
\frac{\partial^2 f}{\partial x^2}<0
\qquad\text{and}\qquad
\frac{\partial^2 f}{\partial y^2}<0
$$

and min happen when 

$$
\frac{\partial^2 f}{\partial x^2}>0
\qquad\text{and}\qquad
\frac{\partial^2 f}{\partial y^2}>0
$$

okay??? is it that easy?? okay let's *assume* so and ask our selves why would that be

well $\frac{\partial^2 f}{\partial x^2}$ and $\frac{\partial^2 f}{\partial y^2}$ having the 
same **sign** it means that if we move in x-direction or y-direction we are curving in the same
way (not like before one **up** one **down**) either **up** i.e min or **down** i.e max, you might start to get
feeling something is coming notice something we are only talking about x-direction and y-direction
yeah it might be true that both agree on the way surface curves, which means yeah moving along x-axis
we will go up and moving in y-axis we will move up so it must be min, well obviously not because there's
directions in between those condtions can be true and yet in another dirction in between disgrees with them

{{<wanim>}}

from manim import *
import numpy as np


class MinMax6(Scene):
    def construct(self):
        axes = Axes(
            x_axis_config={
                "color": RED,
                "include_ticks": False,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_ticks": False,
                "include_tip": True,
            },
        )

        r = 3
        angle = ValueTracker(0)

        vec = always_redraw(
            lambda: Line(
                start=axes.c2p(0, 0),
                end=axes.c2p(
                    r * np.cos(angle.get_value()),
                    r * np.sin(angle.get_value()),
                ),
                color=YELLOW,
            )
        )

        self.add(axes, vec)
        while True:
            self.play(
                angle.animate.set_value(angle.get_value() + 2 * PI),
                run_time=4,
                rate_func=linear,
            )

{{</wanim>}}

for example $\frac{\partial^2 f}{\partial x^2} > 0$  and $\frac{\partial^2 f}{\partial y^2} > 0$ 
and yet in some other direction (hint mixed partials) says hey we are going down, okay play with next graph
btw values on the right represent second partial derivatives $\frac{\partial^2 f}{\partial x^2}$, $\frac{\partial^2 f}{\partial y^2}$
and blue one along the blue curve, don't worry about calcultion it's irrelevant for the story

{{<wanim>}}

import numpy as np
from manim import *


class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    # ManimGL-compatible parametric surface wrapper

    def get_parametric_surface(
        self,
        func,
        color=BLUE_E,
        opacity=0.9,
        **kwargs
    ):
        return Surface(
            lambda u, v: self.c2p(*func(u, v)),
            fill_color=color,
            checkerboard_colors=False,
            fill_opacity=opacity,
            **kwargs
        )

    # ManimGL-compatible parametric curve wrapper

    def get_parametric_curve(
        self,
        func,
        t_range=(0, 1),
        color=YELLOW,
        **kwargs
    ):
        return ParametricFunction(
            lambda t: self.c2p(*func(t)),
            t_range=t_range,
            color=color,
            **kwargs
        )

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for start, end in segs:
            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape
		
		

class MinMax(InteractiveThreeDScene):

    def blueprint(self):

        self.set_camera_orientation(
            phi=65 * DEGREES,
            theta=-45 * DEGREES,
            gamma=0,
        )

        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            z_range=(-60, 140, 20),
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "unit_size": 0.04,
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        # Original function

        def eq(x, y):
            return x**2 + 4*x*y + y**2

        # First partial derivatives

        def px_eq(x, y):
            return 2*x + 4*y

        def py_eq(x, y):
            return 4*x + 2*y

        # Second partial derivatives

        def pxx_eq(x, y):
            return 2

        def pyy_eq(x, y):
            return 2

        # Second derivative in radial direction

        def rr_eq(theta):
            return 2 * (1 + 4*np.cos(theta)*np.sin(theta))

        # Surface

        surface = axes.get_parametric_surface(
            lambda x, y: [x, y, eq(x, y)],
            u_range=(-5, 5),
            v_range=(-5, 5),
            color=GREEN_E,
            opacity=0.1,
            resolution=(48, 48),
            stroke_width=0,
            stroke_opacity=0,
        )

        self.add(surface)

        # Cross-section curves

        def get_zx_curve(y, color=YELLOW):
            return axes.get_parametric_curve(
                lambda x: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.08),
                color=color,
                stroke_opacity=0.2,
            )

        def get_yz_curve(x, color=PURPLE):
            return axes.get_parametric_curve(
                lambda y: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.08),
                color=color,
                stroke_opacity=0.2,
            )

        zx_lines = [
            get_zx_curve(y * 0.25)
            for y in range(-20, 21)
        ]

        yz_lines = [
            get_yz_curve(x * 0.25)
            for x in range(-20, 21)
        ]

        self.add(*zx_lines, *yz_lines)

        # Sliders

        angle_slider = Slider(
            start=[-4.5, -3.2, 0],
            end=[-0.5, -3.2, 0],
            value_range=(-PI, PI),
            init_value=-PI / 4,
            color=BLUE,
        )

        x_slider = Slider(
            start=[1, -3.2, 0],
            end=[5, -3.2, 0],
            value_range=(-5, 5),
            init_value=1,
            color=RED,
        )

        y_slider = Slider(
            start=[-4.5, -3.8, 0],
            end=[-0.5, -3.8, 0],
            value_range=(-5, 5),
            init_value=1,
            color=GREEN,
        )
        mid_slider = Slider(
            start=[1, -3.8, 0],
            end=[5, -3.8, 0],
            value_range=(-np.sqrt(50) / 2, np.sqrt(50) / 2),
            init_value=1,
            color=PURPLE,
        )

        angle_label = MathTex(r"\theta", color=BLUE).scale(0.8)
        x_label = MathTex("x", color=RED).scale(0.8)
        y_label = MathTex("y", color=GREEN).scale(0.8)
        mid_label = MathTex("r", color=PURPLE).scale(0.8)

        angle_label.next_to(angle_slider, LEFT, buff=0.2)
        x_label.next_to(x_slider, LEFT, buff=0.2)
        y_label.next_to(y_slider, LEFT, buff=0.2)
        mid_label.next_to(mid_slider, LEFT, buff=.2)

        self.add_fixed_in_frame_mobjects(
            angle_slider,
            x_slider,
            y_slider,
            mid_slider,
            angle_label,
            x_label,
            y_label,
            mid_label,
        )

        # Radial cross-section

        def get_radial_curve(angle):
            return axes.get_parametric_curve(
                lambda r: [
                    r * np.cos(angle),
                    r * np.sin(angle),
                    eq(
                        r * np.cos(angle),
                        r * np.sin(angle),
                    ),
                ],
                t_range=(-np.sqrt(50) / 2, np.sqrt(50) / 2, 0.08),
                color=BLUE,
            )

        radial_curve = get_radial_curve(angle_slider.get_value())

        def update_radial(m):
            angle = angle_slider.get_value()
            m.become(get_radial_curve(angle))

        radial_curve.add_reaction(update_radial)

        # Axis-aligned curves

        xl = axes.get_parametric_curve(
            lambda x: [x, 0, eq(x, 0)],
            t_range=(-5, 5, 0.08),
            color=RED,
        )

        yl = axes.get_parametric_curve(
            lambda y: [0, y, eq(0, y)],
            t_range=(-5, 5, 0.08),
            color=GREEN,
        )

        self.add(radial_curve, xl, yl)

        # Second derivative values

        x0 = x_slider.get_value()
        y0 = y_slider.get_value()

        pxx_value = DecimalNumber(
            pxx_eq(x0, y0),
            num_decimal_places=3,
            color=RED,
        ).scale(0.8)

        pyy_value = DecimalNumber(
            pyy_eq(x0, y0),
            num_decimal_places=3,
            color=GREEN,
        ).scale(0.8)

        rr_value = DecimalNumber(
            rr_eq(angle_slider.get_value()),
            num_decimal_places=3,
            color=BLUE,
        ).scale(0.8)

        pxx_value.to_corner(UR, buff=0.5)

        pyy_value.next_to(
            pxx_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        rr_value.next_to(
            pyy_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        pxx_value.add_reaction(
            lambda m: m.set_value(
                pxx_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        pyy_value.add_reaction(
            lambda m: m.set_value(
                pyy_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        rr_value.add_reaction(
            lambda m: m.set_value(
                rr_eq(angle_slider.get_value())
            )
        )

        self.add_fixed_in_frame_mobjects(
            pxx_value,
            pyy_value,
            rr_value,
        )

        def update_dx(m):
            x = x_slider.get_value()
            m.move_to(
                axes.c2p(x, 0, eq(x, 0))
            )

        def update_dy(m):
            y = y_slider.get_value()
            m.move_to(
                axes.c2p(0, y, eq(0, y))
            )
        def update_dm(m):
            x = mid_slider.get_value() * np.cos(angle_slider.get_value())
            y = mid_slider.get_value() * np.sin(angle_slider.get_value())
            m.move_to(
                axes.c2p(x, y, eq(x, y))
            )

        x_point = Dot3D().set_color(RED)
        y_point = Dot3D().set_color(GREEN)
        mid_point = Dot3D().set_color(PURPLE)

        x_point.add_reaction(update_dx)
        y_point.add_reaction(update_dy)
        mid_point.add_reaction(update_dm)

        update_dx(x_point)
        update_dy(y_point)

        self.add(x_point, y_point, mid_point)

    def construct(self):
        pass

{{</wanim>}}

did you see it even though the second partials $\frac{\partial^2 f}{\partial x^2} = 2>0$, $\frac{\partial^2 f}{\partial y^2} = 2 > 0$ have the same
sign it's obviously not **min** or **max**, since both positive you might think this has to be min (play with x,y slider you can see if you just see only those you can only go up), since first partials are zero, and both second partials
are positive it means we move away from the critical point we are going to get heigher so we must be at minumum **wrong**, because follow the blue(purple slider)
path and you can get lower, as you can see, so now what, well intuation says we don't want to have the same sign only x-axis and y-axis
we want to have the same sign along any direction, something like below

{{<wanim>}}

import numpy as np
from manim import *


class MyThreedAxes(ThreeDAxes):
    def __init__(
        self,
        activeScene,
        x_range=(-6.0, 6.0, 1.0),
        y_range=(-5.0, 5.0, 1.0),
        z_range=(-4.0, 4.0, 1.0),
        z_axis_config=None,
        z_normal=DOWN,
        depth=None,
        x_custom=False,
        x_ticks_handler=lambda x: Tex(str(x)),
        y_custom=False,
        y_ticks_handler=lambda x: Tex(str(x)),
        z_custom=False,
        z_ticks_handler=lambda x: Tex(str(x)),
        **kwargs
    ):
        super().__init__(
            x_range=x_range,
            y_range=y_range,
            z_range=z_range,
            z_axis_config=z_axis_config,
            z_normal=z_normal,
            depth=depth,
            **kwargs,
        )

        self.scene = activeScene

        def attach_custom_tick_values(
            handler,
            xyz_range,
            to_axes_point
        ):
            ticks_vg = VGroup()

            steps_in_negative = int(xyz_range[0] / xyz_range[2])
            steps_in_positive = int(xyz_range[1] / xyz_range[2])

            start = steps_in_negative if steps_in_negative < 0 else 0
            end = steps_in_positive

            pos_value = xyz_range[0]

            for tick_value in range(start, end + 1):
                ticks_vg.add(
                    handler(tick_value)
                    .scale(0.4)
                    .move_to(to_axes_point(pos_value))
                )
                pos_value += xyz_range[2]

            return ticks_vg

        if x_custom:
            self.x_ticks = attach_custom_tick_values(
                x_ticks_handler,
                x_range,
                lambda value: self.c2p(value, -0.35, 0)
            )
            self.add(self.x_ticks)

        if y_custom:
            self.y_ticks = attach_custom_tick_values(
                y_ticks_handler,
                y_range,
                lambda value: self.c2p(-0.35, value, 0)
            )
            self.add(self.y_ticks)

        if z_custom:
            self.z_ticks = attach_custom_tick_values(
                z_ticks_handler,
                z_range,
                lambda value: self.c2p(0, -0.35, value)
            )
            self.add(self.z_ticks)

        # Coordinate planes

        self.xy_plane = Surface(
            lambda u, v: self.c2p(u, v, 0),
            u_range=x_range[:2],
            v_range=y_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(RED, GREEN)

        self.yz_plane = Surface(
            lambda u, v: self.c2p(0, u, v),
            u_range=y_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(GREEN, BLUE)

        self.zx_plane = Surface(
            lambda u, v: self.c2p(u, 0, v),
            u_range=x_range[:2],
            v_range=z_range[:2],
            resolution=(32, 32),
            checkerboard_colors=False,
            fill_opacity=0.3,
            stroke_width=0,
        ).set_color_by_gradient(BLUE, RED)

        self.xy_plane_active = False
        self.yz_plane_active = False
        self.zx_plane_active = False

        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    # ManimGL-compatible parametric surface wrapper

    def get_parametric_surface(
        self,
        func,
        color=BLUE_E,
        opacity=0.9,
        **kwargs
    ):
        return Surface(
            lambda u, v: self.c2p(*func(u, v)),
            fill_color=color,
            checkerboard_colors=False,
            fill_opacity=opacity,
            **kwargs
        )

    # ManimGL-compatible parametric curve wrapper

    def get_parametric_curve(
        self,
        func,
        t_range=(0, 1),
        color=YELLOW,
        **kwargs
    ):
        return ParametricFunction(
            lambda t: self.c2p(*func(t)),
            t_range=t_range,
            color=color,
            **kwargs
        )

    def toggle_xy_plane(self):
        if self.xy_plane_active:
            self.scene.remove(self.xy_plane)
        else:
            self.scene.add(self.xy_plane)

        self.xy_plane_active = not self.xy_plane_active

    def toggle_yz_plane(self):
        if self.yz_plane_active:
            self.scene.remove(self.yz_plane)
        else:
            self.scene.add(self.yz_plane)

        self.yz_plane_active = not self.yz_plane_active

    def toggle_zx_plane(self):
        if self.zx_plane_active:
            self.scene.remove(self.zx_plane)
        else:
            self.scene.add(self.zx_plane)

        self.zx_plane_active = not self.zx_plane_active

    def toggle_planes(self):
        self.toggle_xy_plane()
        self.toggle_yz_plane()
        self.toggle_zx_plane()

    def render_contour(
        self,
        x_range,
        y_range,
        level,
        eq,
        step=0.1,
        color=YELLOW
    ):
        segs = get_contour_lines(
            x_range,
            y_range,
            step,
            level,
            eq
        )

        shape = VGroup()

        for start, end in segs:
            shape.add(
                Line(
                    start=self.c2p(*start, level),
                    end=self.c2p(*end, level),
                    color=color,
                )
            )

        return shape
	
class MinMax(InteractiveThreeDScene):

    def blueprint(self):

        self.set_camera_orientation(
            phi=65 * DEGREES,
            theta=-45 * DEGREES,
            gamma=0,
        )

        axes = MyThreedAxes(
            activeScene=self,
            x_custom=True,
            y_custom=True,
            z_custom=True,
            z_range=(-60, 140, 20),
            x_axis_config={
                "color": RED,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_tip": True,
            },
            z_axis_config={
                "unit_size": 0.04,
                "color": BLUE,
                "include_tip": True,
            },
        )

        axes.toggle_planes()
        self.add(axes)

        # Original function

        def eq(x, y):
            return x**2 + y**2 + x**4 + y**4

        # First partial derivatives

        def px_eq(x, y):
            return 2*x + 4*x**3

        def py_eq(x, y):
            return 2*y + 4*y**3

        # Second partial derivatives

        def pxx_eq(x, y):
            return 2 + 12*x**2

        def pyy_eq(x, y):
            return 2 + 12*y**2

        # Second derivative in radial direction

        def rr_eq(r, theta):
            c = np.cos(theta)
            s = np.sin(theta)

            return 2 + 12*r**2*(c**4 + s**4)

        # Surface

        surface = axes.get_parametric_surface(
            lambda x, y: [x, y, eq(x, y)],
            u_range=(-5, 5),
            v_range=(-5, 5),
            color=GREEN_E,
            opacity=0.1,
            resolution=(48, 48),
            stroke_width=0,
            stroke_opacity=0,
        )

        self.add(surface)

        # Cross-section curves

        def get_zx_curve(y, color=YELLOW):
            return axes.get_parametric_curve(
                lambda x: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.08),
                color=color,
                stroke_opacity=0.2,
            )

        def get_yz_curve(x, color=PURPLE):
            return axes.get_parametric_curve(
                lambda y: [x, y, eq(x, y)],
                t_range=(-5, 5, 0.08),
                color=color,
                stroke_opacity=0.2,
            )

        zx_lines = [
            get_zx_curve(y * 0.25)
            for y in range(-20, 21)
        ]

        yz_lines = [
            get_yz_curve(x * 0.25)
            for x in range(-20, 21)
        ]

        self.add(*zx_lines, *yz_lines)

        # Sliders

        angle_slider = Slider(
            start=[-4.5, -3.2, 0],
            end=[-0.5, -3.2, 0],
            value_range=(-PI, PI),
            init_value=-PI / 4,
            color=BLUE,
        )

        x_slider = Slider(
            start=[1, -3.2, 0],
            end=[5, -3.2, 0],
            value_range=(-5, 5),
            init_value=1,
            color=RED,
        )

        y_slider = Slider(
            start=[-4.5, -3.8, 0],
            end=[-0.5, -3.8, 0],
            value_range=(-5, 5),
            init_value=1,
            color=GREEN,
        )

        mid_slider = Slider(
            start=[1, -3.8, 0],
            end=[5, -3.8, 0],
            value_range=(-np.sqrt(50) / 2, np.sqrt(50) / 2),
            init_value=1,
            color=PURPLE,
        )

        angle_label = MathTex(r"\theta", color=BLUE).scale(0.8)
        x_label = MathTex("x", color=RED).scale(0.8)
        y_label = MathTex("y", color=GREEN).scale(0.8)
        mid_label = MathTex("r", color=PURPLE).scale(0.8)

        angle_label.next_to(angle_slider, LEFT, buff=0.2)
        x_label.next_to(x_slider, LEFT, buff=0.2)
        y_label.next_to(y_slider, LEFT, buff=0.2)
        mid_label.next_to(mid_slider, LEFT, buff=0.2)

        self.add_fixed_in_frame_mobjects(
            angle_slider,
            x_slider,
            y_slider,
            mid_slider,
            angle_label,
            x_label,
            y_label,
            mid_label,
        )

        # Radial cross-section

        def get_radial_curve(angle):
            return axes.get_parametric_curve(
                lambda r: [
                    r * np.cos(angle),
                    r * np.sin(angle),
                    eq(
                        r * np.cos(angle),
                        r * np.sin(angle),
                    ),
                ],
                t_range=(-np.sqrt(50) / 2, np.sqrt(50) / 2, 0.08),
                color=BLUE,
            )

        radial_curve = get_radial_curve(angle_slider.get_value())

        def update_radial(m):
            angle = angle_slider.get_value()
            m.become(get_radial_curve(angle))

        radial_curve.add_reaction(update_radial)

        # Axis-aligned curves

        xl = axes.get_parametric_curve(
            lambda x: [x, 0, eq(x, 0)],
            t_range=(-5, 5, 0.08),
            color=RED,
        )

        yl = axes.get_parametric_curve(
            lambda y: [0, y, eq(0, y)],
            t_range=(-5, 5, 0.08),
            color=GREEN,
        )

        self.add(radial_curve, xl, yl)

        # Second derivative values

        x0 = x_slider.get_value()
        y0 = y_slider.get_value()
        r0 = mid_slider.get_value()
        theta0 = angle_slider.get_value()

        pxx_value = DecimalNumber(
            pxx_eq(x0, y0),
            num_decimal_places=3,
            color=RED,
        ).scale(0.8)

        pyy_value = DecimalNumber(
            pyy_eq(x0, y0),
            num_decimal_places=3,
            color=GREEN,
        ).scale(0.8)

        rr_value = DecimalNumber(
            rr_eq(r0, theta0),
            num_decimal_places=3,
            color=BLUE,
        ).scale(0.8)

        pxx_value.to_corner(UR, buff=0.5)

        pyy_value.next_to(
            pxx_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        rr_value.next_to(
            pyy_value,
            DOWN,
            aligned_edge=RIGHT,
            buff=0.3,
        )

        pxx_value.add_reaction(
            lambda m: m.set_value(
                pxx_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        pyy_value.add_reaction(
            lambda m: m.set_value(
                pyy_eq(
                    x_slider.get_value(),
                    y_slider.get_value(),
                )
            )
        )

        rr_value.add_reaction(
            lambda m: m.set_value(
                rr_eq(
                    mid_slider.get_value(),
                    angle_slider.get_value(),
                )
            )
        )

        self.add_fixed_in_frame_mobjects(
            pxx_value,
            pyy_value,
            rr_value,
        )

        # Moving points

        def update_dx(m):
            x = x_slider.get_value()
            m.move_to(
                axes.c2p(x, 0, eq(x, 0))
            )

        def update_dy(m):
            y = y_slider.get_value()
            m.move_to(
                axes.c2p(0, y, eq(0, y))
            )

        def update_dm(m):
            r = mid_slider.get_value()
            theta = angle_slider.get_value()

            x = r * np.cos(theta)
            y = r * np.sin(theta)

            m.move_to(
                axes.c2p(x, y, eq(x, y))
            )

        x_point = Dot3D().set_color(RED)
        y_point = Dot3D().set_color(GREEN)
        mid_point = Dot3D().set_color(PURPLE)

        x_point.add_reaction(update_dx)
        y_point.add_reaction(update_dy)
        mid_point.add_reaction(update_dm)

        update_dx(x_point)
        update_dy(y_point)
        update_dm(mid_point)

        self.add(x_point, y_point, mid_point)

    def construct(self):
        pass

{{</wanim>}}

if you played with it a bit you can see we only can go up, so it's must be a min, how do we deal with it, how can we quantify that,
**we want that the sign of second partial (in any direction) to be the same!!!!**, okay what we have is $f(x, y) = ....$, but we can transform
the function to be like $f(\theta, t) = ...$, and that is not that hard to do $x = t * \cos(\theta)$ and $y = t * \sin(\theta)$, with
this new way of looking at the function we can think of the function is taking direction $\theta$ btw is relative to x-axis, and $t$
how much distance in that direction from the origin, play a bit with scene below.

![](/min_max/9.png)

{{<wanim>}}
from manim import *

class MinMax5(InteractiveThreeDScene):
    def blueprint(self):
        self.set_camera_orientation(
            theta=-45 * DEGREES,
			phi=70*DEGREES,
            gamma=0,
        )
        axes = ThreeDAxes(
            x_range=(-3, 3, 1),
            y_range=(-3, 3, 1),
            z_range=(-6, 6, 1),
            x_axis_config={
                "color": RED,
                "include_ticks": False,
            },
            y_axis_config={
                "color": GREEN,
                "include_ticks": False,
            },
            z_axis_config={
                "color": BLUE,
                "include_ticks": False,
            },
        )

        self.add(axes)

        def eq_xy(x, y):
            return (x**2) / 2 + (y**2) / 4 + x*y

        def eq_theta_t(theta, t):
            return (t**2 / 2) * (
                (np.cos(theta)**2 + 1) / 2 + np.sin(2 * theta)
            )

        def pt_eq1(theta, t):
            return t * (
                (np.cos(theta)**2 + 1) / 2 + np.sin(2 * theta)
            )

        def pt_eq2(theta, t):
            return (
                (np.cos(theta)**2 + 1) / 2 + np.sin(2 * theta)
            )


        surface = Surface(
            lambda u, v: axes.c2p(
                u,
                v,
                eq_xy(u, v),
            ),
            u_range=(-3, 3),
            v_range=(-3, 3),
            resolution=(32, 32),
            fill_color=TEAL,
            fill_opacity=0.3,
            stroke_width=0,
        )

        self.add(surface)

        t_range = (-3, 3)
        dt = 0.3
        tpos = 0.2

        angle_slider = Slider(
            start=[-4, -3, 0],
            end=[4, -3, 0],
            value_range=(0, PI),
            init_value=0,
            color=YELLOW,
        )

        self.add_fixed_in_frame_mobjects(angle_slider)

        def get_angle():
            return angle_slider.get_value()

        first_derivative_value = DecimalNumber(
            pt_eq1(get_angle(), tpos),
            num_decimal_places=3,
        ).set_color(YELLOW)

        second_derivative_value = DecimalNumber(
            pt_eq2(get_angle(), 0),
            num_decimal_places=3,
        ).set_color(BLUE)

        first_derivative_value.add_reaction(
            lambda m: m.set_value(pt_eq1(get_angle(), tpos))
        )

        second_derivative_value.add_reaction(
            lambda m: m.set_value(pt_eq2(get_angle(), 0))
        )

        der_values = VGroup(
            first_derivative_value,
            second_derivative_value,
        ).arrange(DOWN, buff=0.2).to_edge(UR)

        self.add_fixed_in_frame_mobjects(der_values)

        def get_slope():
            angle = get_angle()

            return Line(
                start=axes.c2p(
                    (tpos - dt) * np.cos(angle),
                    (tpos - dt) * np.sin(angle),
                    eq_theta_t(angle, tpos) - pt_eq1(angle, tpos) * dt,
                ),
                end=axes.c2p(
                    (tpos + dt) * np.cos(angle),
                    (tpos + dt) * np.sin(angle),
                    eq_theta_t(angle, tpos) + pt_eq1(angle, tpos) * dt,
                ),
                color=YELLOW,
            )

        slope = get_slope()
        slope.add_reaction(lambda m: m.become(get_slope()))

        def get_marker():
            angle = get_angle()

            return Dot3D().set_color(RED).move_to(
                axes.c2p(
                    tpos * np.cos(angle),
                    tpos * np.sin(angle),
                    eq_theta_t(angle, tpos),
                )
            )

        marker = get_marker()
        marker.add_reaction(lambda m: m.become(get_marker()))

        def get_curve():
            angle = get_angle()

            return ParametricFunction(
                lambda t: axes.c2p(
                    t * np.cos(angle),
                    t * np.sin(angle),
                    eq_theta_t(angle, t),
                ),
                t_range=(*t_range, 0.08),
                color=BLUE,
            )

        curve = get_curve()
        curve.add_reaction(lambda m: m.become(get_curve()))

        self.add(curve, slope, marker)


{{</wanim>}}

and remember $\frac{\partial f}{\partial x} = 0$ and $\frac{\partial f}{\partial y} = 0$,
how to read the graph is like this blue number on TOP RIGHT represent second partial derivative
in blue direction, and yellow number represent slope **NEAR** the critical point so you could
see the effect of second partial derivative on it because if we stay at criticl point it's going
to be staying at zero and that does not tell you that much, move slider and you will see that there's
cases where function will go up, and there's cases where it will go down so can not be min or max,
and now we have nice way to talk about it ($f(\theta, t) = ...$), if $\frac{\partial^{2}f}{\partial t^{2}} = ...$
does not change sign in any direction(by that we mean any $\theta$) it means we are at min or max,
okay let's pick example so we are not talking in the skies 
$$
f(x, y) = \frac{x^{2}}{2} + \frac{y^{2}}{4} + x \cdot y
$$

$$
x(t, \theta) = t \cdot \cos(\theta)
$$
$$
y(t, \theta) = t \cdot \sin(\theta)
$$

let's substitute that

$$
F(\theta, t) = f(x(t, \theta), y(t, \theta))
$$

$$
F(\theta, t) = \frac{t^{2}\cos(\theta)^{2}}{2} + \frac{t^{2}\sin(\theta)^{2}}{4} + t^{2}\cos(\theta)\sin(\theta)
$$

$$
F(\theta, t) = \frac{t^2}{2} [\cos(\theta)^{2} + \frac{\sin(\theta)^{2}}{2} + 2 \sin(\theta) \cos(\theta)]
$$
$$
F(\theta, t) = \frac{t^2}{2} [\cos(\theta)^{2} + \frac{\sin(\theta)^{2}}{2} + \sin(2\theta)]
$$

now we could investigate this $$\frac{\partial^{2}f}{\partial t^{2}}$$ if this ever changes sign it means not max nor min

okay in our example it's 

$$
\frac{\partial^{2}f}{\partial t^{2}} = \frac{\cos(\theta)^{2}}{2} + \frac{\sin(\theta)^{2}}{4} + \cos(\theta)\sin(\theta)
$$

so if this sometimes negative sometimes postive it means saddel point, notice something without doing in calc this can sometimes
be postive sometime negative because $\frac{\cos(\theta)^{2}}{2} + \frac{\sin(\theta)^{2}}{4} > 0$ "but **not** bigger than $1/2$"
but notice the other part $\cos(\theta)\sin(\theta) = \sin(2\cdot\theta)/2$ can become $-1/2$ which mean yeah it can become negative btw at this point this is 
just a *feeling* not concerate, 

![](/min_max/10.png)

but hold on why "but not bigger than $1/2$" because of the fractions that we had in the original 
functions $\frac{x^{2}}{2}$ and $\frac{y^{2}}{4}$, which means we could update the original function to be like $2x^{2}$ and $2y^{2}$
instead let's try it

{{<wanim>}}


from manim import *
import numpy as np


class MinMax5(InteractiveThreeDScene):
    def blueprint(self):
        self.set_camera_orientation(
            phi=65 * DEGREES,
            theta=-45 * DEGREES,
            gamma=0,
        )
        axes = ThreeDAxes(
            x_range=(-3, 3, 1),
            y_range=(-3, 3, 1),
            z_range=(-5, 50, 10),
            x_axis_config={
                "color": RED,
                "include_ticks": False,
                "include_tip": True,
            },
            y_axis_config={
                "color": GREEN,
                "include_ticks": False,
                "include_tip": True,
            },
            z_axis_config={
                "color": BLUE,
                "include_ticks": False,
                "include_tip": True,
            },
        )

        self.add(axes)

        def eq_xy(x, y):
            return 2 * x**2 + 2 * y**2 + x * y

        def eq_theta_t(theta, t):
            return t**2 * (2 + np.cos(theta) * np.sin(theta))

        def pt_eq1(theta, t):
            return 2 * t * (2 + np.cos(theta) * np.sin(theta))

        def pt_eq2(theta, t):
            return 2 * (2 + np.cos(theta) * np.sin(theta))

        surface = Surface(
            lambda u, v: axes.c2p(u, v, eq_xy(u, v)),
            u_range=(-3, 3),
            v_range=(-3, 3),
            resolution=(32, 32),
            fill_color=TEAL,
            fill_opacity=0.3,
            stroke_width=0,
        )

        self.add(surface)

        t_range = (-3, 3)
        dt = 0.3
        tpos = 0.2

        angle_slider = Slider(
            start=[-4, -3, 0],
            end=[4, -3, 0],
            value_range=(0, PI),
            init_value=0,
            color=YELLOW,
        )

        self.add_fixed_in_frame_mobjects(angle_slider)

        def get_angle():
            return angle_slider.get_value()

        xy_label = MathTex(
            r"f(x,y)=2x^2+2y^2+xy"
        ).set_color(BLUE)

        theta_t_label = MathTex(
            r"F(\theta,t)=t^2(2+\cos\theta\sin\theta)"
        ).set_color(BLUE)

        function_labels = VGroup(
            xy_label,
            theta_t_label,
        ).arrange(DOWN, aligned_edge=RIGHT, buff=0.2).to_corner(UL)

        first_derivative_value = DecimalNumber(
            pt_eq1(get_angle(), tpos),
            num_decimal_places=3,
        ).set_color(YELLOW)

        second_derivative_value = DecimalNumber(
            pt_eq2(get_angle(), 0),
            num_decimal_places=3,
        ).set_color(BLUE)

        first_derivative_value.add_reaction(
            lambda m: m.set_value(pt_eq1(get_angle(), tpos))
        )

        second_derivative_value.add_reaction(
            lambda m: m.set_value(pt_eq2(get_angle(), 0))
        )

        der_values = VGroup(
            first_derivative_value,
            second_derivative_value,
        ).arrange(DOWN, buff=0.2)

        der_values.to_corner(UR)

        self.add_fixed_in_frame_mobjects(
            function_labels,
            der_values,
        )

        def get_slope():
            angle = get_angle()

            return Line(
                start=axes.c2p(
                    (tpos - dt) * np.cos(angle),
                    (tpos - dt) * np.sin(angle),
                    eq_theta_t(angle, tpos)
                    - pt_eq1(angle, tpos) * dt,
                ),
                end=axes.c2p(
                    (tpos + dt) * np.cos(angle),
                    (tpos + dt) * np.sin(angle),
                    eq_theta_t(angle, tpos)
                    + pt_eq1(angle, tpos) * dt,
                ),
                color=YELLOW,
            )

        slope = get_slope()
        slope.add_reaction(
            lambda m: m.become(get_slope())
        )

        def get_marker():
            angle = get_angle()

            return Dot3D().set_color(RED).move_to(
                axes.c2p(
                    tpos * np.cos(angle),
                    tpos * np.sin(angle),
                    eq_theta_t(angle, tpos),
                )
            )

        marker = get_marker()
        marker.add_reaction(
            lambda m: m.become(get_marker())
        )

        def get_curve():
            angle = get_angle()

            return ParametricFunction(
                lambda t: axes.c2p(
                    t * np.cos(angle),
                    t * np.sin(angle),
                    eq_theta_t(angle, t),
                ),
                t_range=(*t_range, 0.08),
                color=BLUE,
            )

        curve = get_curve()
        curve.add_reaction(
            lambda m: m.become(get_curve())
        )

        self.add(curve, slope, marker)

{{</wanim>}}

as you can see go in any direction you want second partial is positive, and slope is postive *near* it,
which means move any way you can, you can only go up, which means we are at min, that's nice, which
means if somehow we can answer whehter $\frac{\partial^{2}f}{\partial t^{2}}$ will not change sign 
we can answer whether it's min or max or saddel, but before we move on, can we write $\frac{\partial^{2}f}{\partial t^{2}}$
relative to the original function instead of all the $\cos(\theta)$, $\sin(\theta)$ flying around, i imagine
that would be tricky to deal with, btw we don't need $F(\theta, t)$ we care only about second derivative with
respect to $t$, so let's do it,

remeber we have
$$
F(\theta, t) =  f(x, y)
$$

and we know that

$$
x = t \cdot \cos(\theta) \qquad
y = t \cdot \sin(\theta)
$$

and our question is how does $F$ changes as we change $t$ well we know it's going to change the same way $f(x, y)$ changes,
using *chain rule* (it would help if you learn a bit about chain rule before you move on) we'll have

$$
dx = \dot{x} \cdot dt \qquad dy = \dot{y} \cdot dt
$$

i.e changing a $t$ a bit would lead to changing $x(\theta, t)$ and $y(\theta, t)$, which in turn changes $f(x, y)$

and we know that changing x by $dx$ alone is 

$$
df = \frac{\partial f}{\partial x} \cdot dx
$$

and changing y by $dy$

$$
df = \frac{\partial f}{\partial y} \cdot dy
$$

so changing $t$ by $dt$ which in turn changes $x(\theta, t)$ and $y(\theta, t)$ it mean just combine both changes. (classic chain rule)

$$
df = \frac{\partial f}{\partial x} \cdot \dot{x} \cdot dt + \frac{\partial f}{\partial y} \cdot \dot{y} \cdot dt
$$

and we know 

$$
\dot{x} = \cos(\theta) \quad \dot{y} = \sin(\theta)
$$

which means


$$
df = \frac{\partial f}{\partial x} \cdot \cos(\theta) \cdot dt + \frac{\partial f}{\partial y} \cdot \sin(\theta) \cdot dt
$$

$$
\frac{\partial f}{\partial t}= \frac{\partial f}{\partial x} \cdot \cos(\theta) + \frac{\partial f}{\partial y} \cdot \sin(\theta) 
$$

doing the same again would get you

$$
\frac{\partial^{2} f}{\partial t^{2}}= \frac{\partial^{2} f}{\partial x^{2}} \cdot \cos(\theta)^{2} + 2 \cdot \frac{\partial^{2} f}{\partial y \partial x} \cdot \cos(\theta) \sin(\theta) + \frac{\partial^{2} f}{\partial y^{2}} \cdot \sin(\theta)^{2}
$$

let's factor out $\cos(t)^{2}$

$$
\frac{\partial^2 f}{\partial t^2} = \cos^2(\theta) \left[ \frac{\partial^2 f}{\partial x^2} + 2\tan(\theta)\frac{\partial^2 f}{\partial y\partial x} + \tan^2(\theta)\frac{\partial^2 f}{\partial y^2} \right]
$$


remember why are we here if somehow can guarantee that second partial always have the same sign we are either **min** or **max**, notice something second partial does not really depend on $t$,
only on $\theta$ so let's think of this function, it's a function of $\theta$ only and not changing sign really mean either the function is always above the line $y=0$ or below it,

![](/min_max/11.png)

which means that if we think of this as normal function it does not have any roots, and remember all partials involved in the equations are constants so don't get intimidated by them, the only variable in play is $\theta$

and looking at the factored out part $\cos(\theta)^{2}$ has no say in the answer because it's always positive, so let's not care about it, and just get rid of it and make it like new function

$$
h(\theta) = \left[ \frac{\partial^2 f}{\partial x^2} + 2\tan(\theta)\frac{\partial^2 f}{\partial y\partial x} + \tan^2(\theta)\frac{\partial^2 f}{\partial y^2} \right]
$$

did you see it???

let's set $X = tan(\theta)$

$$
\left[ X^2\frac{\partial^2 f}{\partial y^2} + 2X\frac{\partial^2 f}{\partial y \partial x} +   \frac{\partial^2 f}{\partial x^2}\right]
$$

this is just quadratic formula, which means in order for the entire story to be min/max it should not have any solution?? why well because if it has solution
it means it corossed $y=0$ line, which means sometimes it was negative and sometimes it's postive so the original surfaces in some direction it's going up, and some other direction it's going doing, so no min or max.

and in order to have no solution 

$$
\sqrt{4 \cdot \frac{\partial^2 f}{\partial y \partial x}^{2} - 4 \cdot \frac{\partial^2 f}{\partial y^2} \cdot \frac{\partial^2 f}{\partial x^2}<0}
$$

i.e

$$
\frac{\partial^2 f}{\partial y^2} \cdot \frac{\partial^2 f}{\partial x^2} - \frac{\partial^2 f}{\partial y \partial x}^{2} > 0
$$

now we can answer the question easy whether it's saddel point or not, now we know it's either min or max, that's it
but which one? don't worry this is easy because we know that if $\frac{\partial^2 f}{\partial t^2} > 0$ it's curving up,
i.e we should be at MIN if $\frac{\partial^2 f}{\partial t^2} < 0$  it's MAX, okay!!! then how do we know if $\frac{\partial^2 f}{\partial t^2}$ is negative or positive,
what are we going to plug values and check??, well no need to do so because notice  what is being multipled by $ X^{2} $, that is the one controlling whether qudractice is curving up or down, postive means up, negative going down.

$$
\left[ X^2\frac{\partial^2 f}{\partial y^2} + 2X\frac{\partial^2 f}{\partial y \partial x} +   \frac{\partial^2 f}{\partial x^2}\right]
$$


so if $\frac{\partial^2 f}{\partial y^2}>0$ it means surface curving up i.e min, dah, and it does not matter if it's $\frac{\partial^2 f}{\partial x^2}$,
because we already established that they should be curving in the same direction, that's why you might find online $\frac{\partial^2 f}{\partial x^2}$ used, and you
could reach the same if you factored out $\sin(\theta)$ instead of $\cos(\theta)$ earlier
