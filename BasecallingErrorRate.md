The BasecallingErrorRate Class contains the constructor:
* public BasecallingErrorRate(String settingFilePath)

and the following functions:
* void generate(String settingFilePath)
* void age()
* double getValue(int i, int j)
* String getBase(int i)
* double getInsertionProb()
* double getInsertionExtProb()
* double getDeletionProb()
* double getDeletionExtProb()
* int getRow(char a)

Its duty is to read a ".setting" file wich contains the prob. of a base change, insertion and deletion and store the data in some static variables.

# public BasecallingErrorRate(String settingFilePath)

Calls the function generate(settingFilePath).

# void generate(String settingFilePath)

Reads a ".setting" File and stores the gain information in the static variables:
* double[4][4] transProbMatrix (from Base _ to Base _ %possibility)
* double insertionProb
* double insertionExtProb
* double deletionProb
* double deletionExtProb

# void age()

Worsens the values of the variables.