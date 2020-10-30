At the top of the file there is a dictionary variable called data that holds all the variables needed to run the GA.  Putting them all in a dictionary allows the program to pass the entire dictionary into a function rather than having to pass every variable needed. This allows our function calls to be short and more easily readable. You want to run `python BiconeMainFunction.py start` once at the beginning of the bash script then `python BiconeMainFunction.py cont` for all subsequent generations in a run.<br />

If the start argument is given:<br />
1. Create a new group<br />
2. Generate random genes using the **generate_new_group()** class function<br />
3. Write the genes to a csv<br />

If the cont argument is given:<br />
1. Create an empty group called _current_gen_
2. read in the csv using **data_reader()** which appends the individuals and their fitness scores to current_gen
3. Create an empty group called _winner_group_
4. Run **tournament()** on current_gen which appends winners to winner_group
5. Run **roulette()** on current_gen which appends winners to winner)group
6. Create an empty group called _offspring_
7. Run **crossover()** on winner_group which appends crossed over genes to the offspring group
8. Run **mutation()** on winner_group which appends crossed over genes to the offspring group
9. Run **reproduction()** on winner_group which appends crossed over genes to the offspring group
10. Write offspring genetic data to a csv using **data_writer()**



