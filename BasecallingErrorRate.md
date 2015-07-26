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

# double getValue(int i, int j)

Returns the value of transProbMatrix[i][j].

# String getBase(int i)

Returns what Base is in Line i.

#double getInsertionProb()

Returns the value of InsertionProb.

#double getInsertionExtProb()

Returns the value of InsertionExtProb.

#double getDeletionProb()

Returns the value of DeletionProb.

#double getDeletionExtProb()

Returns the value of DeletionExtProb.

#int getRow(char a)

Returns in which line of the matrix Base char a is represented.  