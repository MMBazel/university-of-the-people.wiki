## Chapter 9 - Case Study: Word Play

### 9.1 Reading Word Lists
* Open a plain text file

fin = open('words.txt')
* the built-in function open takes the name of the file as a parameter and returns a
file object you can use to read the file
- fin is a common name for a file object used for input

file object methods:
* fin.readline() - reads characters from the file until it gets to a newline and returns the result as a string; the file object keeps track of where it is in the file, so if you call readline again, you get the next word
* 


* if it’s the newline character that’s bothering you, we can get rid of it with the
string method strip:

>>> line = fin.readline()
>>> word = line.strip()
>>> word
'aahed'

* You can also use a file object as part of a for loop. This program reads words.txt and
prints each word, one per line:

fin = open('words.txt')
for line in fin:
word = line.strip()
print(word)


### 9.3 Search
def has_no_e(word):
for letter in word:
if letter == 'e':
return False
return True

### 9.4 Looping with Indices
def is_abecedarian(word):
i = 0
while i < len(word)-1:
if word[i+1] < word[i]:
return False
i = i+1
return True


## Chapter 14 - Files

### 14.1 Persistence
* some programs are transient & others are persistent (i.e. run for a period of time)
* ex's of persistent programs - operating systems (run on whatever device) & web servers (run all the time waiting for requests to come in)
* simplest way for programs to maintain their data is by reading & writing text files
* can also store state of the program i na pickle file

### 14.2 Reading & Writing
* To write a file: fout = open('output.txt', 'w')
* open returns a file object that provides methods for working with the file. The write
method puts data into the file.

>>> line1 = "This here's the wattle,\n"

>>> fout.write(line1)

* When you are done writing, you should close the file.
>>> fout.close()\\

### 14.3 Format Operator

* Can use the format operator % -

- first operand - format string - contains 1+ format sequences (specify how the second operand is formatted)

- If there is more than one format sequence in the string, the second argument has to be a
tuple. Each format sequence is matched with an element of the tuple, in order

-ex: 

>>> camels = 42
>>> '%d' % camels
'42'


###  14.4 Filenames and paths

* files are organized into directories
* os module provides functions for working with files & directories 
* examples:

>>> import os

>>> cwd = os.getcwd()

os.getcd - returns the name of the current directory

* path: string like '/home/dinsdale' that identifies a file or directory

* relative path: A simple filename, like memo.txt is also considered a path, but it is a relative path because
it relates to the current directory. If the current directory is /home/dinsdale, the filename
memo.txt would refer to /home/dinsdale/memo.txt.

* absolute path: A path that begins with / does not depend on the current directory; it is called an absolute
path. To find the absolute path to a file, you can use os.path.abspath:
>>> os.path.abspath('memo.txt')
'/home/dinsdale/memo.txt

* os.path: provides other functions for working with filenames and paths

>>> os.path.exists('memo.txt')
True

* os.path.isdir: 

If it exists, os.path.isdir checks whether it’s a directory:
>>> os.path.isdir('memo.txt')
False
>>> os.path.isdir('/home/dinsdale')
True

* os.path.isfile: 


