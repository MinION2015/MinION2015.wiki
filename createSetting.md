The create Setting class contains the constructor:

* createSettingFile(String sourcepath, String outputPath, int dimension)

and the functions:

* void calculate(String sourcepath)
* void print(String outputPath, int dimension)

The class creates based on a blast file a setting file 

Configuration of the setting file:

* 1D or 2D
* A#0.2 for A to A#% for A to T#% for A to G#% for A to C
* T#% for T to A#% for T to T#% for T to G#% for T to C
* G#% for G to A#% for G to T#% for G to G#% for G to C
* C#% for C to A#% for C to T#% for C to G#% for C to C
* IN#% for an - Insertion
* IN_ext#% for an extension
* OUT#% to delete a Base
* OUT_ext#% for an extension

# createSettingFile(String sourcepath, String outputPath, int dimension)

Calculates the values and stores them with calculate(sourcepath)
and saves them to a file with print(outputPath,dimension).

# calculate(String sourcepath)

Reads a Blast file and stores the probabilities

# print(String outputPath, int dimension)

Creates a file in outputPath in which the variables get saved.