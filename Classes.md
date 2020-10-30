# **Classes**

The most important concept needed for understanding the code is to understand the python classes. The 2 classes are the `Individual` and `Group` classes. The Individual object holds 2 pieces of data: the chromosome and the fitness. The Group object holds an array of Individual objects. No functions in the Individual class need to be called and no parts of the program create Individual objects. The program only creates Group objects and calls Group functions because the Group class interacts with the Individual class. Below I will outline the functions and constructors for both classes.

`class **Individual**:`<br />
_chromosome_ - An array with all 6 genes for the individual [radius_1, length_1, angle_1, radius_2, length_2, angle_2]<br />
_fitness_ - the fitness score of the individual object

`def pass_chromosome(self):`<br />
passes the chromosome array to the Group class 

`def pass_fitness(self):`<br />
passes the fitness data to the Group class

`def generate_chromosome(self, data):`<br />
creates a chromosome with random genes, the min and max value for each gene is taken from the dictionary `data` in the main function


***

`class **Group**:`<br />
_group_size_ - the number of total Individual objects in the Group object<br />
_individual_array_ - an array of Individual objects<br />
_number_of_genes_ - not currently in use but potentially used for more flexibility in adding more genes to the chromosome

`def generate_new_group(self,dict):`<br />
Creates the first group in a new run, it loops for every Individual in the input group_size (the initial population value). In each iteration of the loop it creates a new Individual object and then calls the Individual class function `generate_chromosome` to give that newly created Individual a random chromosome. The newly created Individual is then appended to the individual_array for the Group.

`def add_individual(self, chromosome, fitness):`<br />
Takes in the chromosome for an Individual and the fitness score. It uses these parameters to create a new Individual object which it then appends to the Individual array. It also increases the group_size variable by 1. This function is similar to the array.append() function except it appends Individuals to the Group.

`def return_size(self):`<br />
Returns the group_size variable

`def return_number_of_genes(self):`<br />
Returns the number of genes in the Individual chromosomes

`def return_fitness(self,individual):`<br />
Returns the fitness of the Individual at the index given when called

`def return_chromosome(self,individual):`<br />
Returns the chromosome of the Individual at the index given when called

`def print_all(self):`<br />
Returns the chromosomes of all individuals in the Group

`def gene_mutator(self, individual, gene, data):`<br />
Takes in the individual index that is to be mutated, the index of the gene that needs to be mutated and the relative min and max cutoffs for each gene. The mutator then will generate a new gene at the index given for the given Individual. This then returns the newly mutated chromosome.


