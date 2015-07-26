The BasecallingErrorRate Class contains the constructor:
* public BasecallingErrorRate(String settingFilePath)

and the following functions:
* void generate(String settingFilePath)
* void age(){
* double getValue(int i, int j)
* String getBase(int i)
* double getInsertionProb()
* double getInsertionExtProb()
* double getDeletionProb()
* double getDeletionExtProb()
* int getRow(char a)

Its duty is to read a ".setting" file wich contains the prob. of a base change, insertion and deletion.