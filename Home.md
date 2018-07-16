## Logging Docker and System Statistics
In order to get a better understanding of docker resource usage one can use the scripts [docker_stats.sh](https://github.com/dmalysiak/dockerUtils/tree/master/Logging/docker_stats.sh) and [memory_stats.sh](https://github.com/dmalysiak/dockerUtils/tree/master/Logging/memory_stats.sh). These minimal invasive scripts will catch the output of 'docker stats' and 'free' respectively.
Both script can be installed e.g. via cron:
* Copy the script to the 'ubuntu' users' home directory.
* `export EDITOR=nano`
* `crontab -e`
* Add e.g. `*/5 * * * * PATH_TO_SCRIPT`at the bottom of the file
* Ctrl+O followed by enter
* Ctrl+X 

This will set up a script to be triggered every 5 minutes, each time adding an entry to the corresponding log file. The scripts can be parametrized through the parameters `log_threshold=X` and `log_file_count=Y` (which are hardcoded within the script). The value X defines the amount of entries in each file until the log rotation sets in, Y defines the maximal amount of files within the log rotation. For a better understanding let us consider the following example; if we want to log every 5 minutes and keep a rotation history of 4 days we would set X to 288 (since 288*5 equals 60*24 minutes) and Y to 4.
Additionally one can utilize the Matlab/Octave script [plotScalarResource.m](https://github.com/dmalysiak/dockerUtils/tree/master/Logging/plotScalarResource.m) with a call to 'plotScalarResource(...)' in order to digest the log files into reports. An example would be `plotScalarResource("d:\\servicesMemoryUsage.csv","d:\\report.txt","Memory",8,25)` which generates a report file report.txt containing information about the services:

> A total of 7 services with 600 samples, recorded from 10-Jul-2018 08:15:07 to 11-Jul-2018 09:30:03.
>
>--------------- Services sorted with Respect to their Variance of Resource Usage ---------------
>
>service_1                                             : 1.604001  %
>
>...
>
>service_5                                               : 0.000000  %
>
>--------------- Services sorted with Respect to their Mean of Resource Usage ---------------
>
>service_9                                             : 82.313605 %
>
>....
>
>service_3                                               : 0.630000  %
>
>--------------- Services sorted with Respect to their Minimum of Resource Usage ---------------
>
>service_3                                             : 79.830000  %
>
>...
>
>service_6                                               : 0.630000   %
>
>--------------- Services sorted with Respect to their Maximum of Resource Usage ---------------
>
>service_4                                             : 85.480000 %
>
>...
>
>service_1                                               : 0.630000  %
>
>A total of 0.432824% of the available resource was used during the recording period.

Furthermore it will plot the data's variance, mean and history over time. 
![](https://github.com/dmalysiak/dockerUtils/blob/master/docs/images/plots.png)
The last two function parameters `plotScalarResource(...,A,B)` represent subsample factors for the x- and y-labels (i.e. service-names and time values) of the mentioned plots. A higher number will decrease the amount of labels along the corresponding axis.