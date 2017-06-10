If you are here to try out this package and see it in action, you can simply execute the launch files using the demo input arguments provided within this package.  
## kws mode
Pocketsphinx supports keyword spotting mode where you can specify the keyword list to look for. The advantage of this mode is that you can specify a threshold for each keyword so that keyword can be detected in continuous speech. All other modes will try to detect the words from grammar even if you used words which are not in grammar. To find out what a template kwlist looks like, [click here.](https://github.com/Pankaj-Baranwal/pocketsphinx/blob/kinetic-devel/demo/voice_cmd.kwlist)  
  
To test kws mode, use the launch file ```kws.launch``` with the following command:  
```
roslaunch pocketsphinx kws.launch dict:=voice_cmd.dic kws:=voice_cmd.kwlist input:=goforward.raw
```
This will publish a topic ```kws_data``` which publishes the detected keywords.  
The output can be viewed using the following command in a new terminal window:
```
rostopic echo /kws_data
```
If instead of using an audio file as input, you require to use your system's microphone, just remove the ```input``` parameter from the above command:
```
roslaunch pocketsphinx kws.launch dict:=voice_cmd.dic kws:=voice_cmd.kwlist
```