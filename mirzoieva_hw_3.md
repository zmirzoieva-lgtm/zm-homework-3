#1
ps - shows running processes in system
top - displays active processes in real time
echo $$ - shows PID of current shell
#2
sleep 1000 & - runs process in background
jobs - shows background jobs
fg - brings process to foreground
Ctrl+Z - stops process
kill %1 - terminates background job
nohup sleep 1000 & - runs process independent from terminal
#3
nice -n 10 sleep 1000 & - runs process with lower priority
renice -n 5 -p PID - changes priority og running process
ulimit -a - shows system resource limits
#4
df -h - shows disk usage in human readable format
free -h - shows memory usage
