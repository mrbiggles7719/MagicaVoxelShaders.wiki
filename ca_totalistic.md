Create models using custom totalistic rule.  

If you don't know yet, you should go read What is a Cellular Automaton and come back here.  

This shader is designed to be run on a starting set of voxels (a seed), and run over many steps.  Each time you play the shader, it applies (Cellular Automaton) rules to all the voxels.  It sounds trivial, and yet it is stunning what complex and beautiful things that can be produced.. There are virtually infinite possibilities, so generating art this way is more like exploration than creating standard art.  

The **state** of the cell corresponds to a color.   Color 1 == 1st state, 2 == 2nd, etc.   The **stateNum** argument dictates how many states there are, and a cell that does not meet the conditions to stay 'alive' will fade out over all the stateNums until it reaches the last one and is in essence 'dead'.  

This shader is designed to run over many iterations.   You start with your initial conditions (ie some type of seed such as a small cube, etc.)  and you apply the rules you define to the volume.  Each time you play, it applies the same rule to the new states.   

In layman's terms, this is how this shade works:

It goes over every voxel in the volume and it counts the number of **neighbors** it has in the defined neighborhood.  
If the voxel/cell being evaluated has a color in it, it's considered 'alive'.  
If the cell is alive, but has less than the cell numbers set in survivalMin/Max, then the color is incremeted by 1.  If it only has 1 state, then that means it's dead.  
If the cell is alive but has a number that's within the SurvivalMin/Max, then it remains in the same state.
If the cell is already dead, but the neighbor count is within the ranges defined by BirthMan/Max, then taht cell's state/color is set to 1, and the cell is now born.   

# Arguments

## BirthMin/BirthMax
Define ranges for how many neighbors a dead cell must have in order for thar cell to "come alive."  The defaults of 1ean "if the currently evaluated cell is dead, but has exactly q live neighbor. Then this cells new state is alive.  

## SuevivalMin/SurvivalMax
Drfine range for the neighbors a lice cell must have to live in the next timestep.  

## deadCutState
If your number of states (**numStates**) is greater than 1, you can use this arg in conjunction with **lastIteration** to remove all states/colors above this value.  For example, if you 12 states, and set **deadCutState** to 8, it will remove all cells with states of 9,10,11, and 12 on the iteration that matches **lastIteration** 

