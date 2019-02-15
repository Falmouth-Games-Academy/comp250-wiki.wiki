# Noise and Fractals

Yannakakis and Togelius start by saying  "one class of algorithms that are frequently used to generate heightmaps and textures are noise algorithms, many of which are fractal algorithms meaning that they exhibit scale-invariant properties. Noise algorithms are usually fast and easy to use but lack in controllability."

After this the writers go on to say  "Both textures and many aspects of terrain can be fruitfully be represented as two-dimensional matrices of real numbers. The width and height of the matrix map to the x and y dimensions of a rectangular surface." following this its said that in this case a texture is called an intensity map and that "the value of cells correspond directly to the brightness of the associated pixels."\

Terrain is said to be called a heightmap it is explained as "the value of each cell corresponds to the height of the terrain (over some baseline) at that point." this continues by saying "If the resolution with which the terrain is rendered is greater than the resolution of the heightmap, intermediate points on the ground can simply be interpolated between points that do have specified height values." it is said that using this common representation any technique to generate noise could be used to generate terrains and vice versa though these may not be equally suitable.

Yannakakis and Togelius say "It should be noted that in the case of terrains, other representations are possible and occasionally suitable or even necessary. For example, one could represent the terrain in three dimensions, by dividing the space up into voxels (cubes) and computing the three-dimensional voxel grid." this is followed by a example of this which was Minecraft which uses unusually large voxels, it is explained that Voxel grids allow structures that cannot be represented with heightmaps such as caves and overhanging cliffs, but using this requires a larger amount of storage.

Fractals such as midpoint displacement algorithms are in common use for real-time map generation. midpoint displacement is explained as a simple algorithm for generating two-dimensional landscapes by repeatedly sub-dividing a line, the procedure is as follows start with a horizontal line find the mid point of the line and move the line up or down by a random amount, this results in breaking the line in two, this can be repeated for both of new lines and so on until the resolution is reached. Below is the midpoint algorithm visualized

![](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp250-wiki/master/MidpointDisplacement.PNG)




# References