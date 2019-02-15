# Noise and Fractals

Yannakakis and Togelius start by saying  "one class of algorithms that are frequently used to generate heightmaps and textures are noise algorithms, many of which are fractal algorithms meaning that they exhibit scale-invariant properties. Noise algorithms are usually fast and easy to use but lack in controllability."

After this the writers go on to say  "Both textures and many aspects of terrain can be fruitfully be represented as two-dimensional matrices of real numbers. The width and height of the matrix map to the x and y dimensions of a rectangular surface." following this its said that in this case a texture is called an intensity map and that "the value of cells correspond directly to the brightness of the associated pixels."\

Terrain is said to be called a heightmap it is explained as "the value of each cell corresponds to the height of the terrain (over some baseline) at that point." this continues by saying "If the resolution with which the terrain is rendered is greater than the resolution of the heightmap, intermediate points on the ground can simply be interpolated between points that do have specified height values." it is said that using this common representation any technique to generate noise could be used to generate terrains and vice versa though these may not be equally suitable.



