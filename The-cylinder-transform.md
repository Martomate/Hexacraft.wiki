### This page is WIP

In Hexacraft the world is a cylinder. The transformation from coordinates on the cylinder to the coordinates in the universe is, however, not the same as for a normal cylinder. The transformation consists of two parts, where the last one is a normal cylindrical transformation, and the first one is responsible for the warping of the world.

# Derivation of the transformation

## Polar coordinates

![cylinder_transform_polar](https://github.com/Martomate/Hexacraft/wiki/cylinder_transform_polar.png)

### Formula
```
y' = r cos(ϕ)
z' = r sin(ϕ)
```
where
```
r = C exp(2πy / L)
ϕ = 2πz / L
```

### Derivation
## Along the cylinder
### Formula
```
x' = r 2πx / L
```

### Derivation
## Putting it together
### Formula
```
x' = r η
y' = r cos(ϕ)
z' = r sin(ϕ)
```
where
```
η = 2πx / L
r = C exp(2πy / L)
ϕ = 2πz / L
```

### Comments
The coordinates (x, y, z) first get transformed to (η, r, φ). This is the warping stage, producing normal cylindrical coordinates. 

These coordinates are then transformed into (x', y', z') which are the universe coordinates used for drawing things onto the screen among other things. These are, as the name implies, the coordinates we are used to with a standard coordinate system.