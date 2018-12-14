Welcome to the mon-opensource wiki!


# 1. Project title & short description 
## Project title: mon
Super-simple monitoring program.

  `mon` spawned from the needlessly complex
  frustration that tools like [monit](http://mmonit.com/monit/)
  provide, with their awkward DSLs and setup. `mon` is written
  in C, uses less than 400kb of memory, and is incredibly simple
  to set up.

```

Usage: mon [options] <command>

Options:

  -V, --version                 output program version
  -h, --help                    output help information
  -l, --log <path>              specify logfile [mon.log]
  -s, --sleep <sec>             sleep seconds before re-executing [1]
  -S, --status                  check status of --pidfile
  -p, --pidfile <path>          write pid to <path>
  -m, --mon-pidfile <path>      write mon(1) pid to <path>
  -P, --prefix <str>            add a log prefix
  -d, --daemonize               daemonize the program
  -a, --attempts <n>            retry attempts within 60 seconds [10]
  -R, --on-restart <cmd>        execute <cmd> on restarts
  -E, --on-error <cmd>          execute <cmd> on error
  -n, --net                     display network usage of the system
  -M, --memory                  display memory and cpu usage

```

```

  By default `mon(1)` logs to stdio, however when daemonized it will default
  to writing a log file named `./mon.log`. If you have several instances you may
  wish to `--prefix` the log lines, or specify separate files.

```

# 2. Project Popularity

![](https://github.com/mooncinnamon/mon-opensource/blob/master/images/project-popularity.png)

# 3. Project Difficulty

* command code (250 lines)

![](https://github.com/mooncinnamon/mon-opensource/blob/master/images/command-code.png)

* main code (557 lines)
![](https://github.com/mooncinnamon/mon-opensource/blob/master/images/main-code.png)

An example of what the original project does
* The most simple use of `mon(1)` is to simply keep a command running:

```js
$ mon ./myprogram
mon : pid 50395
mon : child 50396
mon : sh -c "./example/program.sh"
one
two
three
```

  You may daemonize mon and disassociate from the term with `-d`:

```js
$ mon ./myprogram -d
mon : pid 50413
```

# 4. Contribution Plan
  * B689021 문유빈: Display cpu usage of the monitoring process
  * B489077 진호용: Display system network usage 
  * B289040 박정민: Display memory usage of the monitoring process

# 5. Result
The original features were simply to keep a command running. We wanted to add how much cpu and memory the command uses. So we added 3 new features to the original project. 

* Network
This feature uses /sys/class/net files to display network information such as packets per seconds and network traffic.
With this feature, you can see suddenly increasing network traffic.

```
$ mon -n 
          time received b/s transmit b/s received pk/s transmit pk/s
12-13 19:04:36       40 b/s      158 b/s        1 pk/s        1 pk/s
12-13 19:04:37       40 b/s      158 b/s        1 pk/s        1 pk/s
12-13 19:04:38       40 b/s      158 b/s        1 pk/s        1 pk/s
12-13 19:04:39       40 b/s      158 b/s        1 pk/s        1 pk/s
12-13 19:04:40      520 b/s      534 b/s        9 pk/s        5 pk/s
12-13 19:04:41      600 b/s      628 b/s       10 pk/s        6 pk/s
12-13 19:04:42      440 b/s      440 b/s        8 pk/s        4 pk/s
12-13 19:04:43      720 b/s      722 b/s       12 pk/s        7 pk/s
12-13 19:04:44      440 b/s      440 b/s        8 pk/s        4 pk/s
12-13 19:04:45       40 b/s      158 b/s        1 pk/s        1 pk/s
```

* CPU and Memory usage
This feature allows you to see CPU usage and memory usage per process.


```
$ mon -M "./myprogram"
mon : child 29209
mon : sh -c "./myprogram"
%CPU %MEM CMD
55.5  0.5 myprogram
%CPU %MEM CMD
54.3  0.4 myprogram
%CPU %MEM CMD
55.2  0.5 myprogram
```

# 6. Restrictions
Options we added are not meant to be used for monitoring programs that don't use the cpu a lot. Also these options are not meant for programs that finish in less than 1 second.

<pre><code>// display memory and CPU usage
      if (monitor->memory) {
        char mpid[10];
        sprintf(mpid, "%d", getpid());    /* the process with this pid starts the command */
                                          /* casting for execlp */
        pid2 = fork();
        if (pid2 == 0) {    /* child */
          int i;
          pid_t ppid = getppid();         /* get pid for the process that runs the command */
          sleep(1);                       
          do {    /* keep displaying until the monitoring process dies */
            if (fork() == 0) {  
              signal(SIGTERM, SIG_DFL);
              signal(SIGQUIT, SIG_DFL);
              execlp("ps", "ps", "-p", mpid, "-o", "%cpu,%mem,cmd", (char *)0);
              perror("execl()");
              exit(1);
            } else {
              wait(NULL);
              sleep(1);
            }
          } while(kill(ppid, 0) == 0);     /* until monitoring process dies */
          exit(0);
        }
        // waitpid(pid2, NULL, 0);
      }
</code></pre>


# 7. Improvements to make
* monitor two or more processes at the same time
* monitor network usage for a single process

# 8. Problems with implementation

* It was difficult to read the status of the process we monitor right after the execution of the process.
* We had some hard moments because of the way processes are handled between different OS.