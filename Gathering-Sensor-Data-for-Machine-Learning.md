Our method of collecting data was to perform swimming motions while reading the outputs of the MPUs repeatedly.  
Our ESP code prints output from the MPUs to serial.  
These printouts should be saved to a log file (we recommend PuTTY over the arduino IDE).  
It will look like this:  

![ypr](https://user-images.githubusercontent.com/58233425/180621557-d1f4a370-cf7d-4461-8d28-92abe553ad0d.png)

ypr stands for yaw, pitch, roll and these are the 3 outputs we get from each MPU.  

![ypr2](https://user-images.githubusercontent.com/58233425/180621604-cf5b9a64-b203-42e6-8f1a-aeb9f9d5d7d3.png)


Then use the python script `data science/datasets/log_parser.py` to parse the log file into a python object which will be used by the tensorflow model.  
The output of the script is a pickle file containing the parsed data in a big list.
