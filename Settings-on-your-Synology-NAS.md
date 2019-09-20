Create a Log Receiving rule in Log Center called **fritzbox**, and set the Log format to IETF. 
Select a free UDP port where Log Center should be listening for events, and enable the rule.

![](https://github.com/biocoder-frodo/FRITZBox-SynologyLogCenterDaemon/raw/master/wiki-images/dsm-log-center-log-receiving-rule.png)

Create a new Triggered Task in the Task Scheduler as shown below:

![](https://github.com/biocoder-frodo/FRITZBox-SynologyLogCenterDaemon/raw/master/wiki-images/dsm-triggered-task.png)

Give the Task a name (e.g. FRITZSyslogDaemon), let it run as user **root**, and let it start at boot time:

![](https://github.com/biocoder-frodo/FRITZBox-SynologyLogCenterDaemon/raw/master/wiki-images/dsm-edit-task.png)

Then, enter the command to run the script on the Task Settings tab and enable the task:
![](https://github.com/biocoder-frodo/FRITZBox-SynologyLogCenterDaemon/raw/master/wiki-images/dsm-edit-task-cmdline.png)

After saving the Task for the first time, you can Run the task, there is no need to restart your NAS first.

