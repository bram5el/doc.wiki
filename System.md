# Linux Commands
## Jobs
The jobs command will list all jobs on the system; active, stopped, or otherwise.
Options for this command include:
```
-l - list PIDs in addition to default info
-n - list only processes that have changed since the last notification
-p - list PIDs only
-r - show only running jobs
-s - show only stopped jobs
```
## Killing jobs 
For killing all the jobs under the bash, enter:

```bash
kill -9 `jobs -ps` 
```

Either you can specify what kind of task you want to finish:
```bash
jobs -ps #lists the process IDs (-p) of the stopped (-s) jobs.
kill -9 `jobs -ps` #sends SIGKILL signals to all of them.
```