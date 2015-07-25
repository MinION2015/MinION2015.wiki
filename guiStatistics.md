guiStatistics contains guistatistics.class.
#guiStatistics
contains a ChartPanel, a double[][] arraz with the porestates, double[] array with the reads and a int value tick. There is a construtor guiStatistics(), two methodes called createDataset1() and createDataset2(), a createChart() methode and a methode updateData(double[] porestates, double reads).

##guiStatistics()
creates a guiStatistics object.

##createDataset1()
computes a database containing the reads due the ticks. Every update the whole database is computed new.
The database is used to create the LineChart.

##createDataset2()
computes a database containing the reads due the ticks. Every update the whole database is computed new.
The database is used to create the BarChart.

##createChart()
calls the createdatabase functions. Gets back 2 databases and compute a LineAndShapeRenderer and a StackedBarRenderer. Mereges them into one CombinedDomainCategoryPlot.

##updateData(double[] porestates, double reads)
updates the chart by computing a new one everytime. Adds the new values to the object values.