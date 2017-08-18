Grammars describe very simple type of the language for command and control, and they are usually written by hand or generated automatically within the code. Grammars usually do not have probabilities for word sequences, but some elements might be weighed. Grammars could be created with JSGF format and usually have extension like .gram or .jsgf.  
  
**To test jsgf grammar mode**, use the launch file ```asr.launch``` with the following command:  
```
roslaunch pocketsphinx asr.launch input:=/home/<your_user_name>/catkin_ws/src/pocketsphinx/demo/goforward.raw dict:=/home/<your_user_name>/catkin_ws/src/pocketsphinx/demo/turtle.dic gram:=/home/<your_user_name>/catkin_ws/src/pocketsphinx/demo/goforward rule:=move2 grammar:=my_grammar
```
  
This will publish a topic ```grammar_data``` which publishes the detected statements.  
The output of this launch file can be viewed using the following command in a new terminal window:  
```
rostopic echo /grammar_data
```
If instead of using an audio file as input, you require to use your system's microphone, just remove the ```input``` parameter from the above command:  
```
roslaunch pocketsphinx asr.launch dict:=/home/<your_user_name>/catkin_ws/src/pocketsphinx/demo/turtle.dic gram:=/home/<your_user_name>/catkin_ws/src/pocketsphinx/demo/goforward rule:=move2 grammar:=my_grammar
```
  

There are two modes which can be employed using this same launch file:  
[grammar mode](https://cmusphinx.github.io/wiki/tutoriallm/#grammars)  
[language model](https://cmusphinx.github.io/wiki/tutoriallm/#language-models)  
  

