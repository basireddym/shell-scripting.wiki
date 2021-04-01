Prime Numbers

```
#!/bin/sh

echo "enter m and n"
read m n

echo "-----------\n"
for a in $(seq $m $n)
do 
    k=0
    for i in $(seq 2 $(expr $a - 1))
    do 
        if [ $(expr $a % $i) -eq 0 ]
        then
            k=1
            break
        fi
     done
     if [ $k -eq 0 ]
     then
        echo "Prime Number is: $a"
     fi
done
```

Output:
```
$./prime.sh 
Enter m and n 
1 30
-----------
 Prime Number is: 1
 Prime Number is: 2
 Prime Number is: 3
 Prime Number is: 5
 Prime Number is: 7
 Prime Number is: 11
 Prime Number is: 13
 Prime Number is: 17
 Prime Number is: 19
 Prime Number is: 23
 Prime Number is: 29
```
