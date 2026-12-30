Introduction

Imagine your Linux server is running slow, and you suspect high CPU or memory utilization. How do you identify which process is consuming the resources?
One of the most commonly used commands for this is top.
1. Execute top
top
The top command provides a real-time view of your Linux system's resource utilization and running processes.
* System-Wide Metrics
* Per-Process Table

2. Understand the header
At the top, you can see:
* Uptime: How long the server has been running.
* Load average: System load over the last 1, 5 and 15 minutes.
* Tasks: Total processes and their states.
* CPU: CPU utilization breakdown.
* Memory: RAM and swap utilization.
In the CPU section, %us represents user space CPU usage, %sy represents system/kernel space CPU usage, and %id represents idle CPU.

3. Understand the process section
Now let's look at the process list.
* PID: Process ID.
* USER: User running the process.
* PR : scheduling Priority.Lower means more priority
* NI- Nice value determines how nice a process is towards other processes competing for CPU. -20 (less nice more priority) 19 more nice lower priority 
* VIRT: Total virtual memory.
* RES: Physical memory occupied.
* %CPU: CPU utilization by the process.
* %MEM: Percentage of physical memory used.
* TIME : Show total cumulative cpu TIME
* COMMAND: Process name.
These columns help us identify which processes are consuming the most resources.

4. Important shortcuts
While running top, you can use these shortcuts:
* Press P to sort processes by CPU utilization.
* Press M to sort by memory utilization.
* Press 1 to view individual CPU core utilization.
* Press c to see the full command.
* Press k to send a signal to a process.
* Press q to exit.
5. Useful commands
You can also use:
top -o %CPU
top -o %MEM
top -p <PID>
top -d 2
These help you sort by CPU, sort by memory, monitor a particular process and change the refresh interval.
Conclusion
So whenever you troubleshoot high CPU or memory utilization on a Linux server, top is one of the first commands you should know.
Follow Oops_to_ops_with_sid for more practical Linux and DevOps tutorials!
