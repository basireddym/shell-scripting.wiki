Extract employees who as not assigned any role.


```
#!/bin/sh

awk '{ if ($2 == NULL) print $1}' employee-role.txt
```

Contents of employee-role.txt 
```
$ cat employee-role.txt 
ajay manager
sunil clerk
varun 
amit manager
tarun peon
deepak 
sunil 
satvik director
```

Output:
```
$ ./extract-lines.sh 
varun
deepak
sunil
```