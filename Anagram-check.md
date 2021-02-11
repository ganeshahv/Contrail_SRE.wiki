Program to check if two strings are anagrams
```
#! /bin/python
s1 = 'fortyfive'
s2= 'overfifty'
s1_dict = {}
s2_dict = {}
count = 0
if len(s1) == len(s2):
    for i in range(len(s1)):
        s1_dict[s1[i]] = s1.count(s1[i])
        s2_dict[s2[i]] = s2.count(s2[i])
    for i in range(len(s1)):
        if s1_dict[s1[i]] == s2_dict[s1[i]]:
            count = count + 1
    if count == len(s1):
         print('%s and %s are Anagrams'%(s1, s2))
    else:
        print('%s and %s are not Anagrams' %(s1, s2))
else:
    print('%s and %s cannot be Anagrams' %(s1, s2))
```