# Pore
On the MinION- Sequencer-Chip there is an Array of Membranes each holding a number of Protein-Nanopores. These Pores generate Data when DNA flows through them, with which the DNA-Sequence can be identified.  With the Pore Class a virtual instance of  a Pore can be generated and a Sequencing Run can be simulated. Therefore it holds a couple of methods, the most important ones being a constructor for the Pore object, a Simulate-method, which runs the Sequencing of a given DNA-Sequence by the Pore Object and a method which checks the State of the Pore during the Run. A Running Time is a number of discrete time steps chosen by the user. The States it can have are Running, Finished, Sleeping, Bored and Dead.

## Most important functions

### Pore(int ageLimit,String outputFormat)
The Constructor creates a Pore by getting an Age Limit and a Output-File-Format, either FastA or FastQ. The Age Limit is the Age of the Pore where it is definitely going to die.  A Pore Object holds a lot of attributes. Some of the most important ones are the finished DNA-Sequence, the state and age of the Pore at current moment in time and the possibilities for going to Sleep, waking up from it and Dying. 

### simulate(Sequence sequence)
The Simulate Function is the essential method, because it handles the simulation of a single DNA Sequence running through the Pore. 
First a subsequence of the given Sequence is generated, because often in reality not the whole Sequence is processed. Then it is edited by an Error Model which returns the final Sequence.  

### checkStatus()
The checkStatus-Method checks for every step in the Run what state the pore is and depending on this it returns that state or changes the State.  In the beginning of its Life the Pore is bored and in this state it can start running or it can die or go to sleep depending on its age.  When it is young it will always start sequencing, because  the probability it will die or go to sleep is very low at that age. When it is running it can either continue running or is finished when the defined time for sequencing a Sequence with a given length is over. 

### tryToDie(int age)/tryToSleep()/tryToWake(int sleepTime)
A random integer between 1 and 100 is generated and depending on the given Parameter of the Pore the possibility
at this index in the array is taken and if the number is less or equal to this number the pore dies/goes to sleep/ wakes. In tryToDie the older the Pore is, the bigger the possibility that the Pore dies. In tryToSleep it depends when the Pore last slept, also counting the time before it was "born" as Sleep. TryToWake depends on how long it slept, meaning with longer sleep the possibility to wake increases.  