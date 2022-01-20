**Binary/Hexadecimal, Bit, Nibble, Byte**

* Binary is a system that computers use to operate. It uses zeros and ones in order to store data. Multiple digits of binary can be used to represent larger numbers and perform operations. It uses powers of 2 in order to represent these numbers. For example, the number 10 can be represented in binary by the value 1010, since it is 2^3+2^1, since those are the "true" values.

* Hexadecimal is similar to binary, however it is a different number system that uses base 16 instead of the base 2 that binary uses. Instead of just 0 and 1 to represent different values, it uses 0123456789ABCDEF. The number 10 in hexadecimal is A, since it is the 10th digit. 

* A bit is the smallest unit of data on a computer

* A byte is the basic unit of information on a computer. It is equivalent to 8 bits

* A nibble is 4 binary digits, or half of a byte

**Data, Data Abstraction**

* Data abstraction is the process of hiding details of the data representation in order to make the data easier to work with. One real life example would be the accessing the internet. In order to access the internet on a computer, all you have to do is click the web browser icon, and you don't have to know how the code and computer process of accessing the internet works. 
```
def converter():
  user = input("Press 1 to convert to Canadian, press 2 to convert to yen, and press 3 to convert to euros: ")

  if(user == "1"):
    currency = int(input("Amount US dollars to Canadian: "))
    convert = currency * 1.25
    return(convert)
  elif(user == "2"):
    currency = int(input("Amount US dollars to yen: "))
    convert = currency * 114.2
    return(convert)
  elif(user == "3"):
    currency = int(input("Amount US dollars to euro: "))
    convert = currency * 0.88
    return(convert)
  else:
    converter()

print(converter())
```

**Lossless/Lossy Compression**

* Lossless compression is the process of reducing the file size of data without losing any of the data. For example, when using a lossless compression algorithm on a picture, the file size gets smaller but the picture quality remains the same. 

* Lossy compression is the process of reducing the file size by losing data. Unlike lossless compression, when using a lossy compression algorithm on an image the file size is reduced at the expense of the quality. 

**Metadata**

* Data about data. For example, metadata for an image file could be the resolution, file type, or dimensions. 

**Computer Network, Parallel/Distributed computing**

* A computer network is the connection of multiple computers in order to share data with each other. Parallel computing is splitting up a task into smaller pieces and running the pieces at the same time on separate computers. Distributed computing is the system in which parts of a software are shared among multiple computers. 

**Protocol, TCP/IP, HTTP**

* A computer protocol is like a set of rules that is followed when transmitting data between computers.

* TCP: Transmission control protocol, checks if all of the data was transmitted properly

* IP: Internet protocol, works with TCP to make sure data is formatted and transmitted correctly

* HTTP: Hypertext transfer protocol, how files are sent to the internet. 

**GET, POST**

* GET is viewing data and not changing it, for example a static html page. POST is viewing data and changing it if the user decides to, like a search page that shows data based on user input.

**Library, Dependencies, Import**

* A library is a collection of prewritten code that can help perform tasks when coding.
```
import random
from monkey import *
from vocab import *

#Random Array Generator---------------------------------

def randArray():
  rArray = []
  for i in range(random.randrange(1, 50)):
    rArray.append(random.randrange(1, 1000))
  return rArray

ranArray = randArray()
print(ranArray)
```
* Dependencies are code that depends on the imported source in order to work

* Import is the process of bringing in external sources to your code

**Web API, REST, FETCH, Async, Request, Response**

* A web API is a way to access information and data from database, essentially allowing two applications to communicate with each other.

* REST API, Representational state transfer API, an API that lets you request data and have it updated 

**Blueprints**

* A plan that is used to create a page 

**MVC**

* Model View Controller, or MVC, shows the information that is obtained from the model, and the controller controls the data that passes through

**Code Sequence, Procedures/Functions, Procedural Abstraction**

* A code sequence is a list of steps in code that are performed in order 

* A procedure/function is a piece of code that's purpose is to perform a task 

OOP, Class, Attribute, Method, Object

CRUD

Sort, Search-Linear/Binary
