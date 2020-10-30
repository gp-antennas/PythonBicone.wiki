# **Classes**

The most important concept to understanding the code is to understand the python classes. The 2 classes are the `Individual` and `Group` classes. The Individual object holds 2 pieces of data: the chromosome and the fitness. The Group object holds an array of Individual objects. No functions in the Individual class need to be called and no parts of the program create Individual objects. The program only creates Group objects and calls Group functions because the Group class interacts with the Individual class. Below I will outline the functions and constructors for both classes.

`class Individual:`<br />
constructor:<br />
_chromosome_ - An array with all 6 genes for the individual [radius_1, length_1, angle_1, radius_2, length_2, angle_2]<br />
_fitness_ - the fitness score of the individual object

`def pass_chromosome(self):`<br />
passes the chromosome array to the Group class 

`def pass_fitness(self):`<br />
passes the fitness data to the Group class

`def generate_chromosome(self, data):`<br />
creates a chromosome with random genes, the min and max value for each gene is taken from the dictionary `data` in the main function


***

`class Group:`<br />
constructor:<br />
_group_size_ - the number of total `Individual` objects in the `Group` object<br />
_individual_array_ - an array of `Individual` objects<br />
_number_of_genes_ - not currently in use but potentially used for more flexibility in adding more genes to the chromosome

`def generate_new_group(self,dict):`<br />
Creates the first group in a new run, it loops for every individual in the input group size (the initial population value). In each iteration of the loop it creates a new Individual object and then calls the Individual class function `generate_chromosome` to give that newly created Individual a random chromosome. The newly created Individual is then appended to the individual_array for the Group.


