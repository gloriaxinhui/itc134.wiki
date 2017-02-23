   * Memory address
   * CPU cycles (also known as CPU time)
   * CPU priority ER NI nice value -> to assign a different CPU priority. 

```
      example to lower the priority of a process:
      renice 16 [-p <PID>]
      where PID is the process id
      example: renice 20 -p 1919
```
   * identity: PID (Process ID) and user
```
      example:
      student@mysql-debian:~$ ps aux | grep term
      student 13675  0.2 0.6 413440 

   * For a visualization of process inheritance 