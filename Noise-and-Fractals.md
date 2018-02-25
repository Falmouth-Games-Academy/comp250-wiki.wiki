# Noise and Fractals

Noise algorithms are a class of algorithm used to generate heightmaps and textures, fractal algorithms are a branch of noise algorithms.

Noise algorithms are usually fast and easy to use, but have a lack of control.

Textures and aspects of terrains can be represented as 2D matrices of real numbers.
The width and height map to x and y of a rectangular surface.
For textures this is an intensity map, and the values of cells correspond to the brightness of the associated pixels.

For terrains the value of each cell corresponds to the height of the terrain (above a base) at that point.
This is called a heightmap.
If the resolution of the rendered terrain is greater than the resolution of the heightmap, intermediate points on the ground can be interpolated between the specified heights.
Any technique used to generate noise could be used to generate terrains, and vice versa, though the suitability may vary

## Representing terrain with voxels
Terrain can be represented in three dimensions by dividing the space into voxels and computing this voxel grid. Minecraft is an example of this using larger voxels than usual. Voxels allow representations of structures that heightmaps can't represent, such as caves and overhanging cliffs, but they require much larger storage.

## Fractals for real time map generation
Fractals such as midpoint displacement algorithms are commonly used for real time map generation. This is a simple algorithm used for generating two dimensional landscapes from a side view by repeatedly dividing a line.
### How midpoint displacement is done
- Start with a horizontal Line.
- Find the midpoint and move up or down by a random amount.
- Repeat for both resulting lines, with a reduced range for random number.
Continue until a sufficient resolution is reached.

## Diamond square algorithm
The diamond square algorithm, a.k.a "the cloud fractal", or "the plasma fractal", is like midpoint displacement but for 3D landscapes.
### How the diamond square algorithm is done
- Start with a square 2D matrix is used with a width and height of (2^n)+1.
- Normalise the initial value of all cells is set to 0, except the four corners which are set to random values in a chosen range (this can be into minus numbers).
- (The diamond step) Find the midpoint of the four corners, and set this cell's value to the average value of the corners then add a random value to the middle cell.
- (The square step) Find the four cells in between the corners. Set each of those to
the average value of the two corners surrounding it. Add a random value to
each of these cells.

## Advanced methods for fractal noise generation
### Perlin noise