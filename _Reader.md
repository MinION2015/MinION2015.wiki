# Reader#
The reader package contains two interfaces: one for filetypes that contain sequences and one for sequences.
The classes that create new filetypeContainingSequences objects hold two array lists, one holding MyException objects thus any error found in the sequence and one holding all correct and gapped sequences.

##FastA/FastQ#
This classes parse each input line. For fasta file the '>' works as guide, for fastq it is assumed, that only accurate file(4 lines) are used. If the program determined a new sequence and header (+ score, additional information) they are checked for errors, like empty header, gaps, letters that shouldn't appear in sequences etc. At any point in time new sequences can be added to the object. They get automatically checked and added to the matching list. 
There is an option to write to a file. It will only write out sequence objects stored in the sequence list, not in the error list.

##FastASequence/FastQSequence#
Each sequence contains of a header, a sequence and a score. It is set to 'null' for fasta sequences by default.
For fastq sequences there is an additional field for additional information. The classes contain getters for all parameters and can return the length of a sequence(score has the same length).