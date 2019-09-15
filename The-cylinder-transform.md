### This page is WIP

In Hexacraft the world is a cylinder. The transformation from coordinates on the cylinder to the coordinates in the universe is, however, not the same as for a normal cylinder. The transformation consists of two parts, where the last one is a normal cylindrical transformation, and the first one is responsible for the warping of the world.

# Derivation of the transformation

## Polar coordinates

[[/images/cylinder_transform_polar.png|cylinder_transform_polar]]

The world in Hexacraft is practically infinite, except in the z-direction where it wraps around the cylinder. Being infinite becomes a problem in the y-direction, where the distance to the center-line of the cylinder is determined. Having and infinite range of y-values would require the cylinder to have infinite radius, which clearly is not the case for normal cylinders. 

To solve this problem one can make the steps toward the center smaller and smaller so that there can be infinitely many steps, but the center is never reached. There are many ways of doing this, so how do we choose the best one? Just like in many other situations where there are too many choices, we introduce some criteria that the transformation needs to fulfill. 

The criteria used in this case say that the geometry of the world should be the same at any depth. For example, a square at depth 0 should still be square if it is moved to depth -100. This can be seen in the figure where the boxes are of similar shape at different depths.

### Formula
```
y' = r cos(φ)
z' = r sin(φ)
```
where
```
r = C exp(2πy / L)
φ = 2πz / L
```

### Derivation

To derive these formulas we start with what we already know: the criteria. As previously stated the shape of an oblect should be similar at all depths. In the image we see that the width of a box is approximately equal to the height of the box, and if the boxes were much smaller these lengths would become more and more equal. This is the basis of the derivation of the folumas above; the ratio between the height and width of these boxes is constant when the boxes get very small.

[[/images/cylinder_transform_polar_variables.png|cylinder_transform_polar_variables]]

Let's say that we start with a square located at (z, y) with side length Δ. In the first figure Δ was 1. The length of the inner width (the part of the small circle) is `r*δφ` and the height is `r(y+Δ)-r(y)`, forming the ratio `(r(y+Δ)-r(y)) / (r*δφ)`. The criteria tells us that this ratio should go to 1 when Δ goes to 0.

[[/images/cylinder_transform_polar_calculation.png|cylinder_transform_polar_calculation]]

After some rewriting (see above) of the ratio we get `dr/dy = 2πr / L`, which is a differential equation with the solution `r = C exp(2πy / L)`. To get the expression for φ we simply scale z so that `z=0` maps to `φ=0` and `z=L` maps to `φ=2π`.

There is, however, still an unknown variable left. The expression for r contains a C. This is not actually a problem, and it only means that we are free to scale the entire world by any factor we want. It allows us to use any unit we want for measuring the lengths in the game. In Hexacraft C is set to `L / (2π)` to avoid problems with clipping, but it can really be any (positive) number.

## Along the cylinder

[[/images/cylinder_transform_x.png|cylinder_transform_x]]

Taking the step from a circle to a cylinder requires the addition of a new dimension, which motivates us to introduce the x-axis. Moving in the x-direction is the same as moving along the cylinder, i.e. without going around it.

On a normal cylinder this would work just fine, but we will soon see that a problem arises on our cylinder. Once again it has to do with preserving the shape of objects at different depths. 

If we think back on the transformation to polar coordinates above we can see that everything becomes smaller when they are closer to the center. The same has to happen in the x-direction as to not make the objects elongated.

### Formula
```
x' = r 2πx / L
```

### Derivation

To derive this formula we can use the same criteria as for the polar transformation. The criteria says that the geometry should be the same at different depths, and an example would be that a square should look roughly like a square at any depth. In the case of the polar transformation the square was placed on the yz-plane, so for this derivation we can use a square placed parallel to the cylinder surface. We want a move in the x-direction and a move in the z-direction to result in the same distance traveled on the cylinder regardless of the y value.

Let's start at `(x, z)` and move a distance Δ in either the x-direction or the z-direction. We will end up at `(x+Δ, z)` and `(x, z+Δ)` respectively. When these coordinates are transformed onto the cylinder we want the coordinate change to be the same in both cases. 

The first case will end up at `(x'(x+Δ, z), r φ(x+Δ, z)` and the second at `(x'(x, z+Δ), r φ(x, z+Δ)`. We already have `φ = 2πz / L`, which is unrelated to x, which means that there is no movement around the cylinder when x is changed. The distance moved is therefore `x'(x+Δ, z) - x'(x, z)` in the first case. 

We also decide that `x'` should be unrelated to `z`, which makes the `x'`-axis point in the same direction as the x-axis. With this restriction the distance moved is `r φ(x, z+Δ) - r φ(x, z)` in the second case.

Since the distance moved in xz-space is Δ in both cases, we would like these expressions to be equal: `x'(x+Δ, z) - x'(x, z) = r φ(x, z+Δ) - r φ(x, z)`. Dividing by Δ we get `(x'(x+Δ, z) - x'(x, z)) / Δ = r (φ(x, z+Δ) - φ(x, z)) / Δ`. If Δ goes to 0 we get `dx'/dx = r dφ/dz = r 2π / L`. This can be solved by integrating both sides with respect to x: `x' = D + r 2πx / L`. Since we want `x' = 0` when `x = 0` we get that `D = 0`, giving us the final formula: `x' = r 2πx / L`.

## Putting it together
### Formula
```
x' = r η
y' = r cos(φ)
z' = r sin(φ)
```
where
```
η = 2πx / L
r = C exp(2πy / L)
φ = 2πz / L
```

### Comments
The coordinates (x, y, z) first get transformed to (η, r, φ). This is the warping stage, producing normal cylindrical coordinates. 

These coordinates are then transformed into (x', y', z') which are the universe coordinates used for drawing things onto the screen among other things. These are, as the name implies, the coordinates we are used to with a standard coordinate system.