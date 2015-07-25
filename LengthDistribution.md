The LengthDistribution package is there for getting lengths for the test sequences.
It contains the LengthDistibution.class and the LengthRate.class.

#LengthDistribution:
LengthDistribution contains a LengthRate Object. There are two different constructors and a methode getting random lengths.

##LengthDistribution(String filename,int window)
The default constructor gets the length possibilities out of data stored in the program, it only needs the window size, specified by the user. A LengthDistribuition object is then created where you can get different random sizes for the sequences. 

##LengthDistribution(int window):
The other constructor is there for getting lengths out of a selected multiple .fasta file. It gets a windows size and the name of a .fasta file and creates possibilities depending on the lengths stored in the .fasta file.

##getRandLength():
returns a double length.
