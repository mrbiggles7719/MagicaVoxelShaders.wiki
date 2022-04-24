This shader allows creation of planets using various noise functions, including simplex, perlin, and Worley noise.   It uses the colors selected for topology and clouds if the cloudlayernum argument is greater than 0.  

== Arguments
=== octaves 
This determines how many noise iterations are called for a given voxel.   Increasing this increases the "detail" of the topology.   
=== freq
The frequency used in the noise functions. This is in essence a zoom for the noise.  
=== amplitude
This influences the output of the resulting noise.   It essentially can make existing features more or less pronounced.   

=== gain
This influences the effect that subsequent octaves have on the initial noise.   Increasing this exaggerates the noise effect on each octave beyond 1.  

 