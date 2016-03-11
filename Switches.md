Run Forrest comes with a number of out of the box switches to allow you to add various functionality.

To view available switches run

```sh
$ runforrest -h
```

```sh
-l -list                list available tasks            <appname> -l
-t -timed               time task execution             <appname> <taskalias> -t
-v -verbose             print exceptions to console     <appname> <taskalias> -v
-m -method              pass method params              <appname> <taskalias> -m arg1 arg2
-c -constructor         pass constructor args           <appname> <taskalias> -c arg1 arg2
-g -group               run a group of tasks            <appname> <groupalias> -g
-p -parra               run a group in paralell         <appname> <groupalias> -g -p
```