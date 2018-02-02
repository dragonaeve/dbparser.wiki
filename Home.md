Welcome to the dbparser wiki!

This parser was written for use with [MLPQ](http://cse.unl.edu/~revesz/MLPQ/mlpq.htm). 

The objective of this project was to learn to create a database using MLPQ and produce spatiotemporal visualizations/animations. Animal migration was the topic chosen. All data used in this project was downloaded from [Movebank](https://www.movebank.org/).

[driver.cpp](https://github.com/dragonaeve/dbparser/blob/master/dbparser/driver.cpp) is the only code for the parser. Different input and output files are simply hard-coded. Txt files are used to create an animal migration database in MLPQ. The data is then used to plot points on the graphical display in MLPQ. 

Example:
![temperature graph](https://github.com/dragonaeve/dbparser/blob/master/temperatureF.JPG)