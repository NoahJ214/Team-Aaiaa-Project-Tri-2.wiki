![](https://upload.wikimedia.org/wikipedia/en/3/3c/George_Floyd_neck_knelt_on_by_police_officer.png)

**Binary/Hexadecimal, Bit, Nibble, Byte**

* Binary is a system that computers use to operate. It uses zeros and ones in order to store data. Multiple digits of binary can be used to represent larger numbers and perform operations. It uses powers of 2 in order to represent these numbers. For example, the number 10 can be represented in binary by the value 1010, since it is 2^3+2^1, since those are the "true" values.

* Hexadecimal is similar to binary, however it is a different number system that uses base 16 instead of the base 2 that binary uses. Instead of just 0 and 1 to represent different values, it uses 0123456789ABCDEF. The number 10 in hexadecimal is A, since it is the 10th digit. 

* A bit is the smallest unit of data on a computer

* A byte is the basic unit of information on a computer. It is equivalent to 8 bits

* A nibble is 4 binary digits, or half of a byte. It is one hexadecimal digit.

![Binary'](https://mrdoran.files.wordpress.com/2016/05/hex-table.png?w=930)


**Data, Data Abstraction**

* Data is information that is stored on a computer 

* Data abstraction is the process of hiding details of the data in order to make the data easier to work with. One example would be converting binary to hexadecimal. We can change 4 digits of binary to one hexadecimal digit, therefore simplifying and abstracting the data.

![abst](https://sites.google.com/a/iharrow.org.uk/compsci/_/rsrc/1439757681618/1-1-data-representation/1-1-2-hexadecimal/3-uses-of-hex-html-mac-debugging/stdcolors.png?height=262&width=320)

**Lossless/Lossy Compression**

* Lossless compression is the process of reducing the file size of data without losing any of the data. For example, when using a lossless compression algorithm on a picture, the file size gets smaller but the picture quality remains the same. 

* Lossy compression is the process of reducing the file size by losing data. Unlike lossless compression, when using a lossy compression algorithm on an image the file size is reduced at the expense of the quality. 

![](https://gisgeography.com/wp-content/uploads/2015/09/Lossy-vs-Lossless-334x425.png)

**Metadata**

* Data about data. For example, metadata for an image file could be the resolution, file type, or dimensions. 

![meta](https://uploads-ssl.webflow.com/6087db3cbaa248cd720ccdc5/614c46bdf145b3468601fc67_Illustration-What%20is%20metadata_%20(1).png)

**Computer Network, Parallel/Distributed computing**

* A computer network is the connection of multiple computers in order to share data with each other. Parallel computing is splitting up a task into smaller pieces and running the pieces at the same time on separate computers. Distributed computing is the system in which parts of a software are shared among multiple computers. 

![parallel](https://static.packt-cdn.com/products/9781787126992/graphics/Insert-Image_01_01.png)

**Protocol, TCP/IP, HTTP**

* A computer protocol is like a set of rules that is followed when transmitting data between computers. 

* TCP: Transmission control protocol, manages the breaking down of data and reassembling at the destination 

* IP: Internet protocol, works with TCP to route each piece of data to make sure that it reaches the right destination

![](https://sourcedaddy.com/windows-xp/images/uti1.gif)

* HTTP: Hypertext transfer protocol, how files are sent to the internet. 
```
aaiaa.crabdance.com
```

![](https://cdn.ttgtmedia.com/rms/onlineimages/whatis-how_http_works_mobile.png)

**GET, POST**

* Both GET and POST are request methods for HTTP. POST sends data to a server, GET requests data from a source.

![](https://s3-us-west-2.amazonaws.com/assertible/blog/swagger-petstore-endpoint-methods.png)

**Library, Dependencies, Import**

* A library is a collection of prewritten code that can help perform tasks when coding.

* Dependencies are code that depends on the imported source in order to work

* Import is the process of bringing in external sources to your code

![libr](https://citrusbug.com/storage/uploads/blog/Python%20Libraries/Top-Python-Libraries.jpg)

```
import random

#Random Array Generator---------------------------------

def randArray():
  rArray = []
  for i in range(random.randrange(1, 50)):
    rArray.append(random.randrange(1, 1000))
  return rArray

ranArray = randArray()
print(ranArray)
```
[Run It](https://replit.com/@TankeeTort/Funny-Code-Code-Code-For-Mr-Mort#main.py)

**Web API, REST, FETCH, Async, Request, Response**

* A web API is a way to access information and data from database, essentially allowing two applications to communicate with each other. API stands for Application Programming Interface

![](https://media.geeksforgeeks.org/wp-content/uploads/20200517143318/WebAPI.jpg)

* REST API, Representational state transfer API, an API that lets you request data and have it updated 

* FETCH is the process of getting data from a database so that the program can utilize it
![fetch](https://iq.opengenus.org/content/images/2019/09/Untitled-1-.png)


* Async is a process that runs independently of other processes, instead of running off of other processes

![](https://miro.medium.com/max/587/1*Y41dOkntUbR3I4UCJBx9Xg.png)

* A request/response is a method that computers use to communicate with each other in a network, it sends messages between objects

**Blueprints**

* Allows APIs to be created on a webpage without having having to set a route in a python file (main.py)
```
nba_api = Blueprint('api', __name__,
                    url_prefix='/nba_api',
                    template_folder='templates',
                    static_folder='static', static_url_path='static/nba_api')
```

**MVC**

* Model View Controller, a frame for developing user interfaces. Model code is informational code, view code is the code that the user interacts with, and controller controls what to do with the user input
![MVC'](https://media.geeksforgeeks.org/wp-content/uploads/MVC-Design-Pattern.png)

**Code Sequence, Procedures/Functions, Procedural Abstraction**

* A code sequence is a list of steps in code that are performed in order 

* A procedure/function is a piece of code that's purpose is to perform a task 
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
[Run It](https://replit.com/@TankeeTort/Funny-Code-Code-Code-For-Mr-Mort#main.py)

**OOP, Class, Attribute, Method, Object**

* OOP is object oriented programming, which is a programming system that revolves around objects and data instead of functions/logic

* A class is a group of one or more objects in OOP that are related

* An attribute is a description/characteristic that is given to an object, used to sort or locate objects easier

* A method is a part of an object that allows it to perform an action

* An object is a variable that can contain data or perform a function
![oop](https://res.cloudinary.com/practicaldev/image/fetch/s--yR9z_YIG--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/q926dojhwqyfbbban1qp.png)

[EXAMPLE OF OBJECT ORIENTED PROGRAMMING](https://replit.com/@TankeeTort/Class#Main.java)

**CRUD**

* Create, read, update, delete, which are the 4 functions that are necessary for a database to run properly

```
@app_crud.route('/')
def crud():
    """obtains all Users from table and loads Admin Form"""
    return render_template("crud.html", table=users_all())


# CRUD create/add
@app_crud.route('/create/', methods=["POST"])
def create():
    """gets data from form and add it to Users table"""
    if request.form:
        po = Users(
            request.form.get("name"),
            request.form.get("email"),
            request.form.get("password"),
            request.form.get("team")
        )
        po.create()
    return redirect(url_for('crud.crud'))


# CRUD read
@app_crud.route('/read/', methods=["POST"])
def read():
    """gets userid from form and obtains corresponding data from Users table"""
    table = []
    if request.form:
        userid = request.form.get("userid")
        po = user_by_id(userid)
        if po is not None:
            table = [po.read()]  # placed in list for easier/consistent use within HTML
    return render_template("crud.html", table=table)


# CRUD update
@app_crud.route('/update/', methods=["POST"])
def update():
    """gets userid and name from form and filters and then data in  Users table"""
    if request.form:
        userid = request.form.get("userid")
        name = request.form.get("name")
        po = user_by_id(userid)
        if po is not None:
            po.update(name)
    return redirect(url_for('crud.crud'))


# CRUD delete
@app_crud.route('/delete/', methods=["POST"])
def delete():
    """gets userid from form delete corresponding record from Users table"""
    if request.form:
        userid = request.form.get("userid")
        po = user_by_id(userid)
        if po is not None:
            po.delete()
    return redirect(url_for('crud.crud'))
```
![binarysearch](https://i0.wp.com/codingqueue.com/wp-content/uploads/2021/03/a3exuz06e9h212pandfr.jpg?fit=1000%2C420&ssl=1)

**Sort, Search-Linear/Binary**

* Linear search is a search that scans the list in order until the element is found

![linear](https://miro.medium.com/freeze/max/570/1*QlhHM_8r-AUnY6I2nyKHnA.gif)

* Binary search continues to divide the list in half until the element is found

```
def binarySearch(array, target, low, high):

    while low <= high:

        mid = low + (high - low)//2

        if array[mid] == target:
            return mid

        elif array[mid] < target:
            low = mid + 1

        else:
            high = mid - 1

    return -1


epicArray = [3, 4, 5, 6, 7, 8, 9]
target = 8

result = binarySearch(epicArray, target, 0, len(epicArray)-1)

if result != -1:
    print("Element has been found at index " + str(result))
else:
    print("Not found")

```
[Run It](https://replit.com/@TankeeTort/Funny-Code-Code-Code-For-Mr-Mort#main.py)


![binarysearch](https://miro.medium.com/max/533/0*D_qH3srKzfov43Yl)
