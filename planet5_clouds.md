This shader allows creation of planets using various noise functions, including simplex, perlin, and Worley noise.   It uses the colors selected for topology and clouds if the cloudlayernum argument is greater than 0.  

== Arguments
=== octaves 
This determines how many noise iterations are called for a given voxel.   Increasing this increases the "detail" of the topology.   
=== freq
The frequency used in the noise functions. This is in essence a zoom for the noise.  
=== amplitude
This influences the output of the resulting noise.   It essentially can make existing features more or less pronounced.   

=== gain
Influences the effect of lacunarity.  

=== lacunarity
This and the gain values influence the topology on octaves beyond 1.    Increasing this has a similar effect to decreasing frequency, but only on the octaves beyond the first.  

=== seed
The seed used for the noise functions. 

=== use Abs
Influences how negative noise values are treated.   0 does means do not use.
 
=== xOffset
The noise offset on the x axis. Param limits prevent me from adding a y and z offset.

=== numCloudColors
This dictates how many of the last selected colors are reserved for the cloud layers.   
 