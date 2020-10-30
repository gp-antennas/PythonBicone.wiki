**Classes**

The most important concept to understanding the code is to understand the python classes. The 2 classes are the `Individual` and `Group` classes. The Individual object holds 2 pieces of data: the chromosome and the fitness. The Group object holds an array of Individual objects. No functions in the Individual class need to be called and no parts of the program create Individual objects. The program only creates Group objects and calls Group functions because the Group class interacts with the Individual class. Below I will outline the functions and constructors for both classes.

`class Individual:`
    `constructor:
     chromosome:` An array with all 6 genes [radius_1, length_1, angle_1, radius_2, length_2, angle_2]

