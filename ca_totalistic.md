Create models using custom totalistic rule.

This shader is designed to run over many iterations.   You start with your initial conditions (ie some type of seed such as a small cube, etc.)  And you apply the rules you define to the volume.  Each time tou play, it applies your rules.   
#= Arguments

## BirthMin/BirthMax - Define ranges for how many neighbors a dead cell must have in order for thar cell to "come alive."  The defaults of 1ean "if the currently evaluated cell is dead, but has exactly q live neighbor. Then this cells new state is alive.  

## SuevivalMin/SurvivalMax
Drfine range for the neighbors a lice cell must have to live in the next timestep.  



