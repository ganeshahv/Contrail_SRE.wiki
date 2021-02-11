Program to check if two strings are palindromic
```
#! /bin/python
s1 = 'listen'
s2= 'silent'
result = True
if len(s1) == len(s2):
    seq_len = len(s1)
    for i in range(0, seq_len):
        if s1[i] != s2[(seq_len-1) -i]:
            result = False
            break
    if result == True:
        print("%s and %s are palindromes" %(s1, s2))
    else:
        print("%s and %s are not palindromes" %(s1, s2))
else:
    print("%s and %s are not palindromes" %(s1, s2))
```