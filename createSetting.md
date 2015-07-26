The create Setting class contains the constructor:

* createSettingFile(String sourcepath, String outputPath, int dimension)

and the functions:

* void calculate(String sourcepath)
* void print(String outputPath, int dimension)

The class creates based on a blast file a setting file 

# createSettingFile(String sourcepath, String outputPath, int dimension)

Calculates the values and stores them with calculate(sourcepath)
and saves them to a file with print(outputPath,dimension).

# calculate(String sourcepath)

Reads a Blast file and stores the probabilities

# print(String outputPath, int dimension)

Creates a file in outputPath in which the variables get saved.