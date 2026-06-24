**Challenge name:** Bandit

**Author:** NIGHTFURY0X01 (Arash)


## 0 => 1 ssh bandit0@bandit.labs.overthewire.org -p 2220

```
bandit0@bandit:~$ ls
readme
bandit0@bandit:~$ cat readme
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If
```

## 1 => 2 ssh bandit1@bandit.labs.overthewire.org -p 2220
```
bandit1@bandit:~$ l
-
bandit1@bandit:~$ cat "./-"
263JGJPfgU6LtdEvgfWU1XP5yac29mFx
```

## 2 => 3 ssh bandit2@bandit.labs.overthewire.org -p 2220
```
bandit2@bandit:~$ ls
--spaces in this filename--
bandit2@bandit:~$ cat ./--spaces\ in\ this\ filename--
MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx
```

## 3 => 4 ssh bandit3@bandit.labs.overthewire.org -p 2220
```
bandit3@bandit:~/inhere$ ls -la
total 12
drwxr-xr-x 2 root    root    4096 Apr  3 15:17 .
drwxr-xr-x 3 root    root    4096 Apr  3 15:17 ..
-rw-r----- 1 bandit4 bandit3   33 Apr  3 15:17 ...Hiding-From-You
bandit3@bandit:~/inhere$ cat ./...Hiding-From-You
2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ
```

## 4 => 5 ssh bandit4@bandit.labs.overthewire.org -p 2220
```
bandit4@bandit:~/inhere$ ls
-file00  -file01  -file02  -file03  -file04  -file05  -file06  -file07  -file08  -file09
bandit4@bandit:~/inhere$ file ./*
./-file00: data
./-file01: data
./-file02: data
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: data

bandit4@bandit:~/inhere$ cat ./-file07
4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw
```

## 5 => 6 ssh bandit5@bandit.labs.overthewire.org -p 2220

```
bandit5@bandit:~$ ls
inhere
bandit5@bandit:~$ cd inhere
bandit5@bandit:~/inhere$ ls
maybehere00  maybehere02  maybehere04  maybehere06  maybehere08  maybehere10  maybehere12  maybehere14  maybehere16  maybehere18
maybehere01  maybehere03  maybehere05  maybehere07  maybehere09  maybehere11  maybehere13  maybehere15  maybehere17  maybehere19

bandit5@bandit:~/inhere$ find . -type f -size 1033c ! -executable
./maybehere07/.file2

bandit5@bandit:~/inhere$ cat ./maybehere07/.file2
HWasnPhtq9AVKe0dmk45nxy20cvUa6EG
```

## 6 => 7  ssh bandit6@bandit.labs.overthewire.org -p 2220

```
bandit6@bandit:~$ ls -la
total 20
drwxr-xr-x   2 root root 4096 Apr  3 15:17 .
drwxr-xr-x 150 root root 4096 Apr  3 15:20 ..
-rw-r--r--   1 root root  220 Mar 31  2024 .bash_logout
-rw-r--r--   1 root root 3851 Apr  3 15:10 .bashrc
-rw-r--r--   1 root root  807 Mar 31  2024 .profile
bandit6@bandit:~$ cd ..
bandit6@bandit:/home$ ls
bandit0   bandit20      bandit3       behemoth0  drifter13    formulaone2  leviathan2  manpage7  narnia2  utumno4   vortex16  vortex5
bandit1   bandit21      bandit30      behemoth1  drifter14    formulaone3  leviathan3  maze0     narnia3  utumno5   vortex17  vortex6
bandit10  bandit22      bandit30-git  behemoth2  drifter15    formulaone5  leviathan4  maze1     narnia4  utumno6   vortex18  vortex7
bandit11  bandit23      bandit31      behemoth3  drifter2     formulaone6  leviathan5  maze2     narnia5  utumno7   vortex19  vortex8
bandit12  bandit24      bandit31-git  behemoth4  drifter3     krypton1     leviathan6  maze3     narnia6  utumno8   vortex2   vortex9
bandit13  bandit25      bandit32      behemoth5  drifter4     krypton2     leviathan7  maze4     narnia7  vortex0   vortex20
bandit14  bandit26      bandit33      behemoth6  drifter5     krypton3     manpage0    maze5     narnia8  vortex1   vortex21
bandit15  bandit27      bandit4       behemoth7  drifter6     krypton4     manpage1    maze6     narnia9  vortex10  vortex22
bandit16  bandit27-git  bandit5       behemoth8  drifter7     krypton5     manpage2    maze7     ubuntu   vortex11  vortex23
bandit17  bandit28      bandit6       drifter0   drifter8     krypton6     manpage3    maze8     utumno0  vortex12  vortex24
bandit18  bandit28-git  bandit7       drifter1   drifter9     krypton7     manpage4    maze9     utumno1  vortex13  vortex25
bandit19  bandit29      bandit8       drifter10  formulaone0  leviathan0   manpage5    narnia0   utumno2  vortex14  vortex3
bandit2   bandit29-git  bandit9       drifter12  formulaone1  leviathan1   manpage6    narnia1   utumno3  vortex15  vortex4
bandit6@bandit:/home$ ls -la
total 600
drwxr-xr-x 150 root         root         4096 Apr  3 15:20 .
drwxr-xr-x  31 root         root         4096 Jun  6 20:50 ..
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit0
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit1
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit10
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit11
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit12
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit13
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit14
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit15
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit16
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit17
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit18
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit19
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit2
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit20
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit21
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit22
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit23
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit24
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit25
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit26
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit27
drwxr-x---   3 bandit27-git bandit27-git 4096 Apr  3 15:17 bandit27-git
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit28
drwxr-x---   3 bandit28-git bandit28-git 4096 Apr  3 15:17 bandit28-git
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit29
drwxr-x---   3 bandit29-git bandit29-git 4096 Apr  3 15:17 bandit29-git
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit3
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit30
drwxr-x---   3 bandit30-git bandit30-git 4096 Apr  3 15:17 bandit30-git
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit31
drwxr-x---   3 bandit31-git bandit31-git 4096 Apr  3 15:17 bandit31-git
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit32
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit33
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit4
drwxr-xr-x   3 root         root         4096 Apr  3 15:17 bandit5
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit6
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit7
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit8
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 bandit9
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth0
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth1
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth2
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth3
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth4
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth5
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth6
drwxr-xr-x   2 root         root         4096 Apr  3 15:17 behemoth7
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 behemoth8
drwxr-xr-x   3 root         root         4096 Apr  3 15:18 drifter0
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter1
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter10
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter12
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter13
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter14
drwxr-xr-x   3 root         root         4096 Apr  3 15:18 drifter15
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter2
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter3
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter4
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter5
drwxr-xr-x   3 root         root         4096 Apr  3 15:18 drifter6
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter7
drwxr-xr-x   3 root         root         4096 Apr  3 15:18 drifter8
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 drifter9
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone0
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone1
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone2
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone3
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone5
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 formulaone6
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton1
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton2
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton3
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton4
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton5
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton6
drwxr-xr-x   2 root         root         4096 Apr  3 15:18 krypton7
drwxr-xr-x   3 root         root         4096 Apr  3 15:19 leviathan0
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan1
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan2
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan3
drwxr-xr-x   3 root         root         4096 Apr  3 15:19 leviathan4
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan5
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan6
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 leviathan7
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage0
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage1
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage2
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage3
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage4
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage5
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage6
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 manpage7
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze0
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze1
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze2
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze3
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze4
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze5
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze6
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze7
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze8
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 maze9
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia0
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia1
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia2
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia3
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia4
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia5
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia6
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia7
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia8
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 narnia9
drwxr-x---   3 ubuntu       ubuntu       4096 Apr  3 15:04 ubuntu
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno0
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno1
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno2
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno3
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno4
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno5
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno6
drwxr-xr-x   2 root         root         4096 Apr  3 15:19 utumno7
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 utumno8
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex0
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex1
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex10
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex11
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex12
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex13
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex14
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex15
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex16
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex17
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex18
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex19
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex2
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex20
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex21
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex22
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex23
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex24
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex25
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex3
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex4
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex5
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex6
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex7
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex8
drwxr-xr-x   2 root         root         4096 Apr  3 15:20 vortex9


bandit6@bandit:/home$ find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
/var/lib/dpkg/info/bandit7.password

bandit6@bandit:/home$ cat /var/lib/dpkg/info/bandit7.password
morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
```

## 7 => 8 ssh bandit7@bandit.labs.overthewire.org -p 2220
```
bandit7@bandit:~$ ls
data.txt
bandit7@bandit:~$ cat data.txt | grep "millionth" 
millionth	dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc
bandit7@bandit:~$ cat data.txt | grep "millionth" | xxd -d

00000000: 6466 7776 7a46 5169 346d 5530 7766 4e62  dfwvzFQi4mU0wfNb
00000016: 464f 6539 526f 5773 6b4d 4c67 3765 4563  FOe9RoWskMLg7eEc
00000032: 0a                                       .

dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc 
```

## 8 => 9 ssh bandit8@bandit.labs.overthewire.org -p 2220
```
bandit8@bandit:~$ ls
data.txt
bandit8@bandit:~$ sort data.txt | uniq -u
4CKMh1JI91bUIZZPXDqGanal4xvAg0JM
```

## 9 => 10 ssh bandit9@bandit.labs.overthewire.org -p 2220
```
bandit9@bandit:~$ ls
data.txt
bandit9@bandit:~$ cat data.txt | base64 -d | grep "="
base64: invalid input
bandit9@bandit:~$ strings data.txt | grep "="
,U=ØÆ
========== the
=>XO
Qe=B
2========== password
=5J"
========== is
=oFt2
9=Dc
Yh6=o
=dØ!#d=
H/=Q
========== FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
bWG=cE>
s=>5j
Æxxhr=*
```
## 10 => 11 ssh bandit10@bandit.labs.overthewire.org -p 2220
```
bandit10@bandit:~$ ls
data.txt
bandit10@bandit:~$ cat data.txt | base64 -d
The password is dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
```

## 11 => 12 ssh bandit11@bandit.labs.overthewire.org -p 2220
```
bandit11@bandit:~$ ls
data.txt
bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
``` 

## 12 => 13 ssh bandit12@bandit.labs.overthewire.org -p 2220
```
bandit12@bandit:~$ ls
data.txt
bandit12@bandit:~$ mktemp -d
/tmp/tmp.9yh2ZT7RWf
bandit12@bandit:~$ cd /tmp/tmp.9yh2ZT7RWf
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cp ~/data.txt .
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
data.txt
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv data.txt hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cat hexdump_data | head
00000000: 1f8b 0808 00da cf69 0203 6461 7461 322e  .......i..data2.
00000010: 6269 6e00 0136 02c9 fd42 5a68 3931 4159  bin..6...BZh91AY
00000020: 2653 5978 ae89 f600 001c 7fff db7d bfef  &SYx.........}..
00000030: 8ff7 f7ff ffc2 ffcd 7cbd 2ee4 dff9 aff3  ........|.......
00000040: ef7b d577 e9f7 adbd dfbb fbff b001 3b30  .{.w..........;0
00000050: 63a0 6806 8326 400d 0031 0000 00d1 a313  c.h..&@..1......
00000060: 2000 001a 034d 1a19 0000 0032 0681 89a6   ....M.....2....
00000070: 9a32 0da9 934c 6847 9220 0034 0346 9a00  .2...LhG. .4.F..
00000080: d340 3462 0006 d4d3 d41a 064d 0308 6868  .@4b.......M..hh
00000090: 0340 1a19 3264 321b 50f5 00c8 01ea 0d00  .@..2d2.P.......
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$  xxd -r hexdump_data compressed_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cat compressed_data | head
4?4??4? ???h?шhz?@4@2d2????????}?????????|?.??????{?w????߻???;0c?h?&@
       ?4`?0?i`
               ?
                ??n???B?.#1ŀp	V1V_/?٩??|LK'ZC??>?????sW}Z0T$?V/???Zx?\;m?????-~8??=?G?P#?:g????};?5?p.??
                                                                                                          ?
                             ?>????Z4??x_ҩ:W?T5?v???"!???V?h?h%9&??`??yb?0??????h?c?? ??x?Cf?%IҸh_+x??(;8??n,a???Q?t????8?2e?(??/*?c)                                                                                                        
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cat hexdump_data 
00000000: 1f8b 0808 00da cf69 0203 6461 7461 322e  .......i..data2.
00000010: 6269 6e00 0136 02c9 fd42 5a68 3931 4159  bin..6...BZh91AY
00000020: 2653 5978 ae89 f600 001c 7fff db7d bfef  &SYx.........}..
00000030: 8ff7 f7ff ffc2 ffcd 7cbd 2ee4 dff9 aff3  ........|.......
00000040: ef7b d577 e9f7 adbd dfbb fbff b001 3b30  .{.w..........;0
00000050: 63a0 6806 8326 400d 0031 0000 00d1 a313  c.h..&@..1......
00000060: 2000 001a 034d 1a19 0000 0032 0681 89a6   ....M.....2....
00000070: 9a32 0da9 934c 6847 9220 0034 0346 9a00  .2...LhG. .4.F..
00000080: d340 3462 0006 d4d3 d41a 064d 0308 6868  .@4b.......M..hh
00000090: 0340 1a19 3264 321b 50f5 00c8 01ea 0d00  .@..2d2.P.......
000000a0: 7a80 d00d 030e 9ea1 a3d2 6231 0346 20c4  z.........b1.F .
000000b0: c801 a068 c200 d188 687a 9a00 0340 0000  ...h....hz...@..
000000c0: 0034 0d34 d034 c8c2 34c8 0c9a 3400 0013  .4.4.4..4...4...
000000d0: 6006 9600 30e0 6902 600b 990b ffd0 6e9e  `...0.i.`.....n.
000000e0: a8fc 1813 42c5 2e19 2331 c580 7009 1956  ....B...#1..p..V
000000f0: 3156 0e5f 2ff4 d9a9 12f3 f97c 4c4b 0127  1V._/......|LK.'
00000100: 5a43 cdd9 3ec3 c4e5 eedb 7357 7d5a 3054  ZC..>.....sW}Z0T
00000110: 1d24 7fc5 562f 1a86 8ac8 5a19 7890 125c  .$..V/....Z.x..\
00000120: 103b 6d80 fbf1 fdec 2d7e 1838 e1ed 3dae  .;m.....-~.8..=.
00000130: 47d8 5023 073f 3a1b 2c10 6784 9c90 b67d  G.P#.?:.,.g....}
00000140: 3ba5 3515 9a10 7002 2eca c60c 38c7 3ccd  ;.5...p.....8.<.
00000150: e3fd 7af3 a647 086c 5e7f 5bd0 d526 128f  ..z..G.l^.[..&..
00000160: ace4 2bd0 d744 e9cf 5182 8886 4a26 a938  ..+..D..Q...J&.8
00000170: f860 c668 c5ad 8444 98e4 cbd8 ca6f c22b  .`.h...D.....o.+
00000180: afa2 3cdc c540 03b2 387b 4309 c9a0 913a  ..<..@..8{C....:
00000190: a9c5 0d39 dab7 9544 b83b dca3 9466 5020  ...9...D.;...fP 
000001a0: 2a3f 3bc8 552d 426f e422 7a99 2cd0 ed62  *?;.U-Bo."z.,..b
000001b0: ac90 0bac 1a3e fbb2 a3e3 5a34 a0c8 785f  .....>....Z4..x_
000001c0: d2a9 3a57 a554 35a8 76df 18da f622 21f6  ..:W.T5.v...."!.
000001d0: b3f0 56ab 68ad 6825 3926 9491 60a1 f979  ..V.h.h%9&..`..y
000001e0: 6203 ad30 0482 1684 d9f3 c0cf 68ac 63b9  b..0........h.c.
000001f0: ed20 ea11 7fb6 78ad 4366 f218 2549 d2b8  . ....x.Cf..%I..
00000200: 0268 5f2b 0678 85de 283b 3807 9aba 6e2c  .h_+.x..(;8...n,
00000210: 1061 04c0 0007 85f4 511e e974 bcc6 cfc8  .a......Q..t....
00000220: 3889 3265 ff28 c2f9 2f2a d163 290b bb90  8.2e.(../*.c)...
00000230: 5274 43e0 0054 86d7 cce2 5933 7dd3 1e95  RtC..T....Y3}...
00000240: 4fb8 4103 fe2e e48a 70a1 20f1 5d13 ecd3  O.A.....p. .]...
00000250: 2afd bb36 0200 00                        *..6...
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv compressed_data compressed_data.gz
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.gz  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ gzip -d compressed_data.gz 
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ xxd compressed_data 
00000000: 425a 6839 3141 5926 5359 78ae 89f6 0000  BZh91AY&SYx.....
00000010: 1c7f ffdb 7dbf ef8f f7f7 ffff c2ff cd7c  ....}..........|
00000020: bd2e e4df f9af f3ef 7bd5 77e9 f7ad bddf  ........{.w.....
00000030: bbfb ffb0 013b 3063 a068 0683 2640 0d00  .....;0c.h..&@..
00000040: 3100 0000 d1a3 1320 0000 1a03 4d1a 1900  1...... ....M...
00000050: 0000 3206 8189 a69a 320d a993 4c68 4792  ..2.....2...LhG.
00000060: 2000 3403 469a 00d3 4034 6200 06d4 d3d4   .4.F...@4b.....
00000070: 1a06 4d03 0868 6803 401a 1932 6432 1b50  ..M..hh.@..2d2.P
00000080: f500 c801 ea0d 007a 80d0 0d03 0e9e a1a3  .......z........
00000090: d262 3103 4620 c4c8 01a0 68c2 00d1 8868  .b1.F ....h....h
000000a0: 7a9a 0003 4000 0000 340d 34d0 34c8 c234  z...@...4.4.4..4
000000b0: c80c 9a34 0000 1360 0696 0030 e069 0260  ...4...`...0.i.`
000000c0: 0b99 0bff d06e 9ea8 fc18 1342 c52e 1923  .....n.....B...#
000000d0: 31c5 8070 0919 5631 560e 5f2f f4d9 a912  1..p..V1V._/....
000000e0: f3f9 7c4c 4b01 275a 43cd d93e c3c4 e5ee  ..|LK.'ZC..>....
000000f0: db73 577d 5a30 541d 247f c556 2f1a 868a  .sW}Z0T.$..V/...
00000100: c85a 1978 9012 5c10 3b6d 80fb f1fd ec2d  .Z.x..\.;m.....-
00000110: 7e18 38e1 ed3d ae47 d850 2307 3f3a 1b2c  ~.8..=.G.P#.?:.,
00000120: 1067 849c 90b6 7d3b a535 159a 1070 022e  .g....};.5...p..
00000130: cac6 0c38 c73c cde3 fd7a f3a6 4708 6c5e  ...8.<...z..G.l^
00000140: 7f5b d0d5 2612 8fac e42b d0d7 44e9 cf51  .[..&....+..D..Q
00000150: 8288 864a 26a9 38f8 60c6 68c5 ad84 4498  ...J&.8.`.h...D.
00000160: e4cb d8ca 6fc2 2baf a23c dcc5 4003 b238  ....o.+..<..@..8
00000170: 7b43 09c9 a091 3aa9 c50d 39da b795 44b8  {C....:...9...D.
00000180: 3bdc a394 6650 202a 3f3b c855 2d42 6fe4  ;...fP *?;.U-Bo.
00000190: 227a 992c d0ed 62ac 900b ac1a 3efb b2a3  "z.,..b.....>...
000001a0: e35a 34a0 c878 5fd2 a93a 57a5 5435 a876  .Z4..x_..:W.T5.v
000001b0: df18 daf6 2221 f6b3 f056 ab68 ad68 2539  ...."!...V.h.h%9
000001c0: 2694 9160 a1f9 7962 03ad 3004 8216 84d9  &..`..yb..0.....
000001d0: f3c0 cf68 ac63 b9ed 20ea 117f b678 ad43  ...h.c.. ....x.C
000001e0: 66f2 1825 49d2 b802 685f 2b06 7885 de28  f..%I...h_+.x..(
000001f0: 3b38 079a ba6e 2c10 6104 c000 0785 f451  ;8...n,.a......Q
00000200: 1ee9 74bc c6cf c838 8932 65ff 28c2 f92f  ..t....8.2e.(../
00000210: 2ad1 6329 0bbb 9052 7443 e000 5486 d7cc  *.c)...RtC..T...
00000220: e259 337d d31e 954f b841 03fe 2ee4 8a70  .Y3}...O.A.....p
00000230: a120 f15d 13ec                           . .]..
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv compressed_data compressed_data.bz2
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.bz2  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ bzip2 -d compressed_data.bz2
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv compressed_data compressed_data.gz
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ gzip -d compressed_data.gz
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cat compressed_data 
data5.bin0000644000000000000000000002400015163755000011242 0ustar  rootrootdata6.bin0000644000000000000000000000033115163755000011244 0ustar???Ah?@???P??M5?*??x(???E']? )@??? [#?t!?@f ?
?}?X?a??/?VY~障?*??R?J?o??{?^?$'??W&?D? ?I?9BY
                                              ?Ԁ?j????U%JQ?`??rE8P??VI]bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ 
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ 
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv compressed_data compressed_data.tar
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ tar -xf compressed_data.tar 
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.tar  data5.bin  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ tar -xf data5.bin
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ xxd data6.bin 
00000000: 425a 6839 3141 5926 5359 da56 495d 0000  BZh91AY&SY.VI]..
00000010: 8cff cfdc 6a00 40c0 7dff e120 5b23 8074  ....j.@.}.. [#.t
00000020: 21fe 8000 0840 0000 6682 1108 004c 0820  !....@..f....L. 
00000030: 0094 0d42 08c8 d340 0034 6868 6232 64f5  ...B...@.4hhb2d.
00000040: 1a1b 536a 6d41 a291 fa91 a608 3432 6200  ..SjmA......42b.
00000050: 1a68 1a62 0068 372d ce29 fc81 0179 0020  .h.b.h7-.)...y. 
00000060: 410d 1eae 1480 d641 68c3 0640 80f9 c150  A......Ah..@...P
00000070: a9a7 4d35 a02a 1b3a d1c2 7828 8fde f445  ..M5.*.:..x(...E
00000080: 1f27 5d8f 1020 2940 9af0 0a95 7ddb 58b0  .'].. )@....}.X.
00000090: 61fa bc2f 9656 597e e99a 9cd3 2a80 c352  a../.VY~....*..R
000000a0: da4a c76f bb87 7b81 5eb6 2427 c180 5726  .J.o..{.^.$'..W&
000000b0: ca44 8220 8149 f339 4259 0b84 d480 896a  .D. .I.9BY.....j
000000c0: 8513 f5fa ee55 1825 4a51 9f60 8080 7f17  .....U.%JQ.`....
000000d0: 7245 3850 90da 5649 5d                   rE8P..VI]
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ bzip2 -d data6.bin
bzip2: Can't guess original name for data6.bin -- using data6.bin.out
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.tar  data5.bin  data6.bin.out  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ tar -xf data6.bin.out
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.tar  data5.bin  data6.bin.out  data8.bin  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ xxd data8.bin
00000000: 1f8b 0808 00da cf69 0203 6461 7461 392e  .......i..data9.
00000010: 6269 6e00 0bc9 4855 2848 2c2e 2ecf 2f4a  bin...HU(H,.../J
00000020: 51c8 2c56 70f3 374d 2977 2b4e 3648 4e4a  Q.,Vp.7M)w+N6HNJ
00000030: f4cc f430 c8b0 f032 4a0d cd2e 362a 4b09  ...0...2J...6*K.
00000040: 7129 77cc e302 003e de32 4131 0000 00    q)w....>.2A1...
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ mv data8.bin data8.gz
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ gzip -d data8.gz
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ ls
compressed_data.tar  data5.bin  data6.bin.out  data8  hexdump_data
bandit12@bandit:/tmp/tmp.9yh2ZT7RWf$ cat data8
The password is FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
```

## 13 => 14 ssh bandit13@bandit.labs.overthewire.org -p 2220
```
bandit13@bandit:~$ ls -la
total 28
drwxr-xr-x   2 root     root     4096 Apr  3 15:17 .
drwxr-xr-x 150 root     root     4096 Apr  3 15:20 ..
-rw-r--r--   1 root     root      220 Mar 31  2024 .bash_logout
-rw-r--r--   1 root     root     3851 Apr  3 15:10 .bashrc
-rw-r-----   1 bandit14 bandit13  467 Apr  3 15:17 HINT
-rw-r--r--   1 root     root      807 Mar 31  2024 .profile
-rw-r-----   1 bandit14 bandit13 1679 Apr  3 15:17 sshkey.private

bandit13@bandit:~$ cat sshkey.private
-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAxkkOE83W2cOT7IWhFc9aPaaQmQDdgzuXCv+ppZHa++buSkN+
gg0tcr7Fw8NLGa5+Uzec2rEg0WmeevB13AIoYp0MZyETq46t+jk9puNwZwIt9XgB
ZufGtZEwWbFWw/vVLNwOXBe4UWStGRWzgPpEeSv5Tb1VjLZIBdGphTIK22Amz6Zb
ThMsiMnyJafEwJ/T8PQO3myS91vUHEuoOMAzoUID4kN0MEZ3+XahyK0HJVq68KsV
ObefXG1vvA3GAJ29kxJaqvRfgYnqZryWN7w3CHjNU4c/2Jkp+n8L0SnxaNA+WYA7
jiPyTF0is8uzMlYQ4l1Lzh/8/MpvhCQF8r22dwIDAQABAoIBAQC6dWBjhyEOzjeA
J3j/RWmap9M5zfJ/wb2bfidNpwbB8rsJ4sZIDZQ7XuIh4LfygoAQSS+bBw3RXvzE
pvJt3SmU8hIDuLsCjL1VnBY5pY7Bju8g8aR/3FyjyNAqx/TLfzlLYfOu7i9Jet67
xAh0tONG/u8FB5I3LAI2Vp6OviwvdWeC4nOxCthldpuPKNLA8rmMMVRTKQ+7T2VS
nXmwYckKUcUgzoVSpiNZaS0zUDypdpy2+tRH3MQa5kqN1YKjvF8RC47woOYCktsD
o3FFpGNFec9Taa3Msy+DfQQhHKZFKIL3bJDONtmrVvtYK40/yeU4aZ/HA2DQzwhe
ol1AfiEhAoGBAOnVjosBkm7sblK+n4IEwPxs8sOmhPnTDUy5WGrpSCrXOmsVIBUf
laL3ZGLx3xCIwtCnEucB9DvN2HZkupc/h6hTKUYLqXuyLD8njTrbRhLgbC9QrKrS
M1F2fSTxVqPtZDlDMwjNR04xHA/fKh8bXXyTMqOHNJTHHNhbh3McdURjAoGBANkU

bandit13@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.

copy and paste sshkey.private in your terminal

YOUR-TERMINAL ~ % sudo nano  sshkey.private 

YOUR-TERMINAL ~ % ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220

```
## 14 => 15 ssh bandit14@bandit.labs.overthewire.org -p 2220
```
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
bandit14@bandit:~$ nc localhost 30000
MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
Correct!
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
```
## 15 => 16 ssh bandit15@bandit.labs.overthewire.org -p 2220
```
bandit15@bandit:~$ cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
Can't use SSL_get_servername
depth=0 CN = SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN = SnakeOil
verify return:1
Correct!
kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```
## 16 => 15 ssh bandit16@bandit.labs.overthewire.org -p 2220
```
bandit16@bandit:~$ nmap -sV -p 31000-32000 localhost
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-06-09 14:02 UTC
Stats: 0:01:19 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 80.00% done; ETC: 14:04 (0:00:20 remaining)
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00016s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo

bandit16@bandit:~$ mktemp -d
/tmp/tmp.IqXwVQp8NW
bandit16@bandit:~$ cd /tmp/tmp.IqXwVQp8NW
bandit16@bandit:/tmp/tmp.IqXwVQp8NW$ cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet > bandit17.key
Can't use SSL_get_servername
depth=0 CN = SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN = SnakeOil
verify return:1
bandit16@bandit:/tmp/tmp.IqXwVQp8NW$ ls
bandit17.key

YOUR_TERMINAL ~ % sudo nano ssh.key 

YOUR_TERMINAL ~ % ssh -i ssh.key bandit17@bandit.labs.overthewire.org -p 2220 

```
## 17 => 18 ssh bandit17@bandit.labs.overthewire.org -p 2220
```
bandit17@bandit:~$ diff passwords.old passwords.new 
42c42
< KxOU4IzbXM8j8HeAWPAXTd1eC77mp1qV
---
> x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
bandit17@bandit:~$ sort passwords.old passwords.new | uniq -u
KxOU4IzbXM8j8HeAWPAXTd1eC77mp1qV
x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
bandit17@bandit:~$ cat passwords.new | grep x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
```
## 18 => 19 ssh bandit18@bandit.labs.overthewire.org -p 2220
```
arash@Arashs-MacBook-Air ~ % ssh bandit18@bandit.labs.overthewire.org -p 2220 ls 
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit18@bandit.labs.overthewire.org's password: 
readme
arash@Arashs-MacBook-Air ~ % ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme 
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit18@bandit.labs.overthewire.org's password: 
cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8

```
## 19 => 20 ssh bandit19@bandit.labs.overthewire.org -p 2220

```
bandit19@bandit:~$ ls
bandit20-do
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
```

## 20 => 21 ssh bandit20@bandit.labs.overthewire.org -p 2220
```
Solution
Using ’netcat’, we can create a connection in server mode - which listens for inbound connection. To have netcat send the password, I use echo and pipe it into netcat. The -n flag is to prevent newline characters in the input. Lastly, we let the process run in the background with &.

bandit20@bandit:~$ cat /etc/bandit_pass/bandit20
0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
bandit20@bandit:~$ echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | nc -lvp 12345 &
[1] 22
bandit20@bandit:~$ Listening on 0.0.0.0 12345
^C
bandit20@bandit:~$ echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | nc -lvp 12345 &
[2] 24
bandit20@bandit:~$ Listening on 0.0.0.0 12345
Connection received on localhost 46194
EeoULMCra2q0dSkYj561DX7s1CpBuOBt
Connection received on localhost 45562
bandit20@bandit:~$ ./suconnect 12345
Read: 0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
Password matches, sending next password
```

## 21 => 22 ssh bandit21@bandit.labs.overthewire.org -p 2220
```
bandit21@bandit:~$ ls -la
total 24
drwxr-xr-x   2 root     root     4096 Apr  3 15:17 .
drwxr-xr-x 150 root     root     4096 Apr  3 15:20 ..
-rw-r--r--   1 root     root      220 Mar 31  2024 .bash_logout
-rw-r--r--   1 root     root     3851 Apr  3 15:10 .bashrc
-r--------   1 bandit21 bandit21   33 Apr  3 15:17 .prevpass
-rw-r--r--   1 root     root      807 Mar 31  2024 .profile
bandit21@bandit:~$ cd /etc/cron.d/ 
bandit21@bandit:/etc/cron.d$ ls
behemoth4_cleanup  cronjob_bandit22  cronjob_bandit24  leviathan5_cleanup    otw-tmp-dir
clean_tmp          cronjob_bandit23  e2scrub_all       manpage3_resetpw_job  sysstat
bandit21@bandit:/etc/cron.d$ cat cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
bandit21@bandit:/etc/cron.d$ cat /usr/bin/cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
bandit21@bandit:/etc/cron.d$ cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q
```

## 22 => 23 ssh bandit22@bandit.labs.overthewire.org -p 2220
```
bandit22@bandit:~$ cat /etc/cron.d/cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
bandit22@bandit:~$ cat /usr/bin/cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
bandit22@bandit:~$ echo I am user bandit23 | md5sum
8ca319486bfbbc3663ea0fbe81326349  -
bandit22@bandit:~$ cat /tmp/8ca319486bfbbc3663ea0fbe81326349
0Zf11ioIjMVN551jX3CmStKLYqjk54Ga
```

## 23 => 24 ssh bandit23@bandit.labs.overthewire.org -p 2220
```
andit23@bandit:~$ cd /var/spool
bandit23@bandit:/var/spool$ cd /tmp
bandit23@bandit:/tmp$ ls
ls: cannot open directory '.': Permission denied
bandit23@bandit:/tmp$ mkdir gameplan
bandit23@bandit:/tmp$ chmod 777 gameplan
bandit23@bandit:/tmp$ chmod 777 gameplan
bandit23@bandit:/tmp$ nano script.sh
Unable to create directory /home/bandit23/.local/share/nano/: No such file or directory
It is required for saving/loading search history or cursor positions.

bandit23@bandit:/tmp$ cd gameplan
bandit23@bandit:/tmp/gameplan$ 
bandit23@bandit:/tmp/gameplan$ nano script.sh
Unable to create directory /home/bandit23/.local/share/nano/: No such file or directory
It is required for saving/loading search history or cursor positions.

bandit23@bandit:/tmp/gameplan$ chmod 777  script.sh
bandit23@bandit:/tmp/gameplan$ cp script.sh /var/spool/bandit24/foo
bandit23@bandit:/tmp/gameplan$ ls
script.sh
bandit23@bandit:/tmp/gameplan$ date
Wed Jun 10 01:33:53 PM UTC 2026
bandit23@bandit:/tmp/gameplan$ date
Wed Jun 10 01:34:19 PM UTC 2026
bandit23@bandit:/tmp/gameplan$ ls
password24  script.sh
bandit23@bandit:/tmp/gameplan$ catpassword24
catpassword24: command not found
bandit23@bandit:/tmp/gameplan$ cat password24
gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8
```

## 24 => 25 ssh bandit24@bandit.labs.overthewire.org -p 2220

```
bandit24@bandit:/tmp/tmp.FSZl4129yf$ nc localhost 30002
I am the pincode checker for user bandit25. Please enter the password for user bandit24 and the secret pincode on a single line, separated by a space.
gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8
Wrong! Please enter the correct current password and pincode. Try again.
/tmp/tmp.FSZl4129yf
bandit24@bandit:~$ cd /tmp/tmp.FSZl4129yf
bandit24@bandit:/tmp/tmp.FSZl4129yf$ nano brute_force_pin.sh
#!/bin/bash

for i in {0000..9999}
do
        echo gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $i >> possibilities.txt
done

cat possibilities.txt | nc localhost 30002 > result.txt

bandit24@bandit:/tmp/tmp.FSZl4129yf$ chmod +x brute_force_pin.sh
bandit24@bandit:/tmp/tmp.FSZl4129yf$  ./brute_force_pin.sh
bandit24@bandit:/tmp/tmp.FSZl4129yf$ ls
brute_force_pin.sh  possibilities.txt  result.txt
bandit24@bandit:/tmp/tmp.FSZl4129yf$ sort result.txt | grep -v "Wrong!"

Correct!
I am the pincode checker for user bandit25. Please enter the password for user bandit24 and the secret pincode on a single line, separated by a space.
The password of user bandit25 is iCi86ttT4KSNe1armKiwbQNmB3YJP3q4
```

## 25 => 26 ssh bandit25@bandit.labs.overthewire.org -p 2220



