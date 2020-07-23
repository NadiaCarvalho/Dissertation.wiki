## Utilization of **My Musical Suggester**

**My Musical Suggester** is composed of three menus: the database menu, the viewpoints menu, and the generation menu.

We can go back and forward between menus, using the _back_ and _next_ buttons in the toolbar at the top of the application, represented in the following picture: 

<img src="https://github.com/NadiaCarvalho/Dissertation/blob/master/wiki/GUI.png" width="500"/>

### Database Menu:

<img style="float: left; margin-right: 1em;" src="https://github.com/NadiaCarvalho/Dissertation/blob/master/wiki/menu_database.png" width="300" markdown="1"/>

In the database menu, we can:

* Load a database by clicking on _Select Database Path_, which will lead to a dialogue, from which a folder can be selected. We can see the Path in blue, next to the button. The path will be saved to a text file and loaded on the next session.

* Choose folders of parsed musical data from the loaded database, by checking the respective checkbox.

* Choose files to parse, by clicking on _Choose Files_. From the dialogue, various files can be selected. After, to start parsing, click on _Parse Files_. To remove files from the list of files to parse click on the respective name's _del_ button.

* Note that when the application is started from Musescore, the opened music is already pre-loaded as the principal music. Otherwise, the last loaded musical file is chosen as the principal music.

### Viewpoints Menu:

<center><img style="float: left" src="https://github.com/NadiaCarvalho/Dissertation/blob/master/wiki/menu_viewpoints.png" width="400" markdown="1"/></center>

In the viewpoints menu, we can:

* Calculate and View Automatic Weights (even if not using, you should start by clicking on this button to see the information).

* View statistical information for every viewpoint in the music loaded, by clicking on the tab of the type of viewpoint we want to observe and search for the viewpoint in the left panel.

* Choose the weights for viewpoint by changing the bar next to _Choose Weight_. To the left, the weight is 0, to the right, it is 100.

* Choose the if the weight is fixed (hard constraint) by clicking on the checkbox next to _Fixed Weight?_.

* Eliminate all weights (all to 0). Note: Then you can set the values you want. At least one must be higher than 0.

* Equalize all weights (all to 50).

### Generation Menu:

<img style="float: left; margin-right: 1em;" src="https://github.com/NadiaCarvalho/Dissertation/blob/master/wiki/menu_oracles.png" width="400" markdown="1"/>

In the generation menu, we can:

* Choose the type of oracle to generate: from a single part and from multiple parts.

* If we choose a single part generation, we must select the part we want to generate.

* Then click on _Generate Oracle_.

* After the oracle is constructed, we must define the number of sequences to generate in the number box.

* Then click on _Generate Sequences_ and wait. A dialogue will appear at the end of the generation.