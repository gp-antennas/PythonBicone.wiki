Use the bar on the right to navigate through the wiki. 

**Overview:**<br />
This Bicone algorithm uses _roulette_ and _tournament_ as the selection methods. The tournament is a k-way tournament, the parameter pool_size in the main function changes the number of competitors in each round of tournaments. The roulette algorithm picks only one individual so the same individual can be selected by both roulette and tournament multiple times. The operators are _mutation_, _reproduction_, and _crossover_. The amount of individuals that go through each selection method and operator can be changed at the beginning of the program. For instance, if it is set to 10% mutation, the chance of mutation isn't 10% but rather exactly 10% of the population will be mutated each generation. The mutation function randomly chooses 1 gene of the 6 potential genes to change, it does this by generating a random number with a **uniform probability within the max and min limits** for whatever variable is chosen. So if the first variable is chosen (radius_1) and the limits are 1cm to 10cm then a random number between those 2 values are generated. This is also how the first generation is created, all variables are chosen with a **uniform distribution** number generator that is constrained between 2 limits. The reproduction operator just clones the individuals that pass through it. The crossover operator is **single-point crossover**, meaning that it randomly chooses a spot in the code and swaps all genetic data after that index. So if index 2 is chosen then genes 2 through 6 are swapped. For more details read the other sections of the wiki. 

**Key Features Summary:**<br />
1. Uniform probability number generator (no gaussian generators for anything)<br /> 
2. Single-Point Crossover<br />
3. Hard cutoffs that can be easily changed<br />
4. K-way tournament<br />
5. Single gene mutation

For new readers, the recommended reading order for the pages in this wiki are:<br />
1. Classes
2. Selection Methods
3. Operators
4. Data Manipulators
5. Main Function

