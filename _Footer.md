# Controller/Runner #
The controller is initialized  by the gui. It's main function is to create all necessary objects to run the program. It holds functions for starting, pausing, resuming and stopping the program, which are executed in the Runner class.
The constructor needs all input parameters of the user, initializes them and creates a new Runner object. Runner is extended by thread. It has the controller as input.

##Controller functions#

###setupModel(int basecalling, String settingfile, String lengthdistFilename, int windowSize)#
This method initializes the model using the user input. If the user provided an own length file it is setup with that, otherwise the default constructors only having the windowsize as parameter is used. The same goes for the basecalling model, with the difference that the default path is provided by the gui and overwritten there in case the user provides a different file. 

###createInputFile(String filename)/createOutputFile(String format)#
This function reads out, what kind of input file the user provided and creates a new input file type accordingly.

###initialize()#
In this method all parameters needed for running the program are created: input and output file, it parses the input file, sets up a new flowcell and a model.
The Runner object runningThread in the controller is getting inzluenzed by the following functions
###startController()#
It calls runningThread.start(). In the Runner class the needed run() function is specified. 

###pause()/resume()/stop()#
This function sets all parameters to paused/resumed/stop. The program should only be able to be resumed if stop hasn't been pressed yet.

###checkIfStoppedYet()#
Checks if the stop button has been pressed yet. Then only the start is supposed to work. This is generally provided by the gui by greying buttons out, but just to be sure we also implemented this function.

## Runner extends Thread#
A new runner object gets the controller as input parameter and its main content is the overwritten run() function from Thread. 
In order to do so it contains a few additional functions:

###initialize()#
It assigns the inputfile,flowcell, totalNumberOfTicks,outputFile and the statistics stored in the controller to a local class variable.

###visualize(guiStatistics)#
This function does nothing but displaying the calculated statistics to the user.

###run()#
Everytime the thread is started again, a new statistics object is created. Then a while loop is entered. It runs as long as the currentNumberOfTicks is smaller then the totalNumberOfTicks and the flowcell still has alive pores. Otherwise the run is endet. 
In each iteration a random sequence from the inputFile is selected and the tick function applied to it. If the user selected real time out put, the flowcell output is continuously written to the file otherwise only when the whole run is executed. It then is waited a user chosen time until the next iteration is run. 
Every tenth total number if ticks the statistics are displayed: for 1000 ticks: 0,100,200,...etc. Always the last statistics bevor the run() funtions ends (doens't work quite right yet), thus, either if time is up or when the flowcell doesn't contain anymore alive flowcell, is displayed. 




















