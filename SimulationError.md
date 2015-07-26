The BasecallingErrorRate Class contains the constructor:

* public SimulationError()

and the functions:

* String[] applyErrorBasecalling(String seqType,String seq,String scoreI)
* String callBase(char letter)



# public SimulationError()

Doesn't do sth. just for initiation

# applyErrorBasecalling(String seqType,String seq,String scoreI)

seqType gives information about the source and output format.
Sequence and Score gets changed and as String[2] returned.

# callBase(char letter)

Gets the source Base and returns either the changed Base or add/del for insertion/deletion.