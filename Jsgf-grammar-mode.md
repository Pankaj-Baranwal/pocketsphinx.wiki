Grammars describe very simple type of the language for command and control, and they are usually written by hand or generated automatically within the code. Grammars usually do not have probabilities for word sequences, but some elements might be weighed. Grammars could be created with JSGF format and usually have extension like .gram or .jsgf.  
  
**To test jsgf grammar mode**, use the launch file ```jsgf.launch``` with the following command:  
```
roslaunch pocketsphinx jsgf.launch input:=goforward.raw dict:=turtle.dic gram:=goforward rule:=move2
```
  
This will publish a topic ```grammar_data``` which publishes the detected statements.  
The output of this launch file can be viewed using the following command in a new terminal window:  
```
rostopic echo grammar_data
```
If instead of using an audio file as input, you require to use your system's microphone, just remove the ```input``` parameter from the above command:  
```
roslaunch pocketsphinx jsgf.launch dict:=turtle.dic gram:=goforward rule:=move2
```