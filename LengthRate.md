#LengthRate:
In the LengthRate the possibilities of the Lengths are stored in an double array. It contains 2 different constructors, a function to get selectedLengths, getseletectedLengths, getdefaultLengths, a function to generated the possibilities and several setters and getters.

##LengthRate(int window)
Constructor that calls the getDefaultLengths methode with a selected window size.

##LengthRate(String filename, int window)
Constructore that calls the methode GetSelectedLengths with a filename and a selected window size.

##saveSelectedLengths(String filename, String outputName)
Reads a multiple .fasta file and analyzes the lengths of different sequences. Calls the methode print to print save the lengths into a .txt file.

##print(int[] LengthsArray, String outputName)
prints the number of found lengths and the lengths into outputname.txt file.

##GetSelectedLengths(String filename,int window)
gets called by the constructor. Works through the Lines and adds a Length to the LengthsArraytemp. After this it uses the generatePossibilities to check get an double[][] Array and return it to the constructor.

##GetDefaultLengths(int window)
Is called by the default constructor. Takes Lengths from LengthList.txt and generates the possibilities relating to the selected window size with the aid of generatePossibilities(mergedArray, window, sumOfSequences).

##generatePossibilities(int[] Lengths,int window,int sumOfSequences)
Generates a double Array with the given Lengths and the chosen window Size. When window isn't a divider of 
the Length of the Array some Sequences can get lost. Returns a double array containing the possibilities.
