**Vocab Competency**
-------------------


[Binary/Hexadecimal, Bit, Nibble, Byte](https://github.com/Rebecca-123/m223_team_lovelace/blob/main/templates/pbl/binary.html): Binary is a system that uses the numbers zero and one. They can be used to store data, perform calculations, and also be used as a on/off or true/false one being true/on and zero being false/off. Hexadecimal is a base-16 numbering system it shows numbers zero to nine and letters A to F which adds up to 16, an example would be 7B316. A Nibble is four bits or half of a byte. A bit is the smallest increment of data storage and you would divide one bit by eight to get a byte.

![lmao'](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTJmnL0VlepU9gdxpnyYguH9HUpjKUJX4loHglYAkK6BOImtu3S5ELMLl3qoKWj-0pxxQ&usqp=CAU)

```
function setConversions(binary) {
      document.getElementById('binary').innerHTML = binary;
      // DOM assignment to Octal conversion
      document.getElementById('octal').innerHTML = parseInt(binary, 2).toString(8);
      // DOM assignment to Hexadecimal conversion
      document.getElementById('hexadecimal').innerHTML = parseInt(binary, 2).toString(16);
      // DOM assignment to Decimal conversion
      let number = parseInt(binary, 2);
      document.getElementById('decimal').innerHTML = parseInt(binary, 2).toString(10);

const BITS = '{{ BITS }}'; let max = '{{ MAX }}'; let MAX = parseInt(max, 10);
  // return string with current value of each bit
  function getBits() {
    let bits = "";
    for(let i = 0; i < BITS; i++) {
      bits = bits + document.getElementById('digit' + i).value;
    }
    return bits;
  }
```

[Data, Data Abstraction](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/templates/crud/search.html): Data Abstraction takes already existing data which is information that the computer stores and uses for example a database is abstracting it from there then putting it else where. It can also be used to reformat code by taking out parts to make it easier to see read and understand.
```
# Search Form
@app_crud.route('/search/')
def search():
    """loads form to search Users data"""
    return render_template("search.html")


# Search request and response
@app_crud.route('/search/term/', methods=["POST"])
def search_term():
    """ obtain term/search request """
    req = request.get_json()
    term = req['term']
    response = make_response(jsonify(users_ilike(term)), 200)
    return response
```

[Lossless/Lossy Compression](): Lossless compression means that the number of digital storage is reduced and the original data is reconstructed an example of this is online image compressors which make the file size smaller but keep the original size of the image and Lossy compression has the same thing happen but just this time the data is not reconstructed. An example for this would be the same thing but the image quality would also worsen.

![lmao'](https://vivadifferences.com/wp-content/uploads/2021/05/images-1.png)

```
Lossless Compression
print("This is source code") --> Converted to executable; this is lossless

Lossy Compression
import requests
url = 'http://file.api.com'
files = {'media': open('blahblah.jpg', 'rb')}
requests.post(url, files=files)
```
[Metadata](): Metadata takes a set of already existing data and gives more information and data on that original piece of data. An example of this could be clicking on properties of a file because it would show data like file size, type of file, when and where it was made which is data on that original file or data.
```
pip install python3
from importlib.metadata import version  
version('python3')

Gets version OF python package (data of data)
```
[Computer Network, Parallel/Distributed computing](): A computer network is a group of computers that gather and share data with each other. Parallel computing has many process that are carried out all at the same time and distributed computing means software from other computers but run as a single system.

![lmao'](https://www.guyhowto.com/wp-content/uploads/2021/02/19_1-Computer-Network.jpg)
![lmao'](https://www.oreilly.com/library/view/distributed-computing-in/9781787126992/assets/e1153739-f551-4f1f-a44a-8effcd193099.png)

[Protocol, TCP/IP, HTTP,](aaiaa.crabdance.com) --> Deployed Website shows HTTP + Protocol use: A protocol is a way that we use to format data and procedures. TCP stands for transmission control protocol and checks if all of the data is transmitted and received like how it was when it was first transmitted. IP stands for internet protocol and is a way we used to format data that is sent on the internet. Last, HTTP stands for hypertext transfer protocol and is how files are sent into the web. Also if we have an "s" at the end of https it means that the website is secured.
![lmao'](https://www.oreilly.com/library/view/http-the-definitive/1565925092/httpatomoreillycomsourceoreillyimages96902.png)
```
aaiaa.crabdance.com
```

[GET, POST](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/main.py): GET refers to viewing something but not changing it in any way. But POST means that it is being changed for example a search feature gets the data and the post would change it if the user decides, going to the server.

![lmao'](https://1.bp.blogspot.com/-4XVpHqLWDSg/X4PUs7P6dWI/AAAAAAAAjyk/sWQQJ4ztHtQUs8GhDnmOdjSecNuqT9EpwCLcBGAsYHQ/w1200-h630-p-k-no-nu/difference_between_get_and_post_method_http.png)

```
@app.route('/ritvik/', methods=['GET', 'POST'])
def Ritvik():
    return render_template("ritvik.html")

```

[Library, Dependencies, Import](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/app_crud.py): A library is a resource that the code uses to import other sources from the web to add on to the page. Dependencies are the version number required for the certain package to run in a specific program. Imports can import files or packages from a library to be used in code. 
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests

from crud.model import Users
```

[Web API, REST, FETCH, Async, Request, Response](https://github.com/Rebecca-123/m223_team_lovelace/blob/main/main.py): An API stands for application program interface and is a framework for making HTTP pages which the data can be pulled out and into your own page. REST stands for representational state transfer and means that allows you to send a request and get a response over and over like an API. Fetch allows you to request for data then when it returns you can use it. Async is short for as asynchronous meaning that it will happen autonomously or by its self. Last, response is what is being pulled back.
```
@app.route('/covid19', methods=['GET', 'POST'])
def covid19():
    url = "https://corona-virus-world-and-india-data.p.rapidapi.com/api"
    headers = {
        'x-rapidapi-key': "dec069b877msh0d9d0827664078cp1a18fajsn2afac35ae063",
        'x-rapidapi-host': "corona-virus-world-and-india-data.p.rapidapi.com"
    }

    response = requests.request("GET", url, headers=headers)

    return render_template("starter/covid19.html", stats=response.json())
```

[Blueprints](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/api/basketball.py): Allows APIs to be created on a webpage without having having to set a route in a python file (main.py)

``` 
nba_api = Blueprint('api', __name__,
                    url_prefix='/nba_api',
                    template_folder='templates',
                    static_folder='static', static_url_path='static/nba_api')
```

[MVC](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/templates/crud/crud.html): MVC stands for model view controller the model handed data logic. The view shows the information that is gain from the model and the controller controls the data that is being passed along.

![lmao'](https://techterms.com/img/lg/mvc_1321.png)
```

<div class="row mb-4 bg-light text-dark rounded-3">

                <div class="col-md-3">
                    <div class="p-5 mb-4 bg-light text-dark rounded-3">
                        <h2>Read</h2>
                        <form method="POST" ID="read" action={{url_for('crud.read')}} >
                            <table id="read_table">
                                <tr><th><label for="read_userid">ID</label></th></tr>
                                <tr>
                                    <td>
                                        <select name="userid" id="read_userid">
                                            <optgroup label="userid">
                                                {% for row in table %}
                                                    <option label="{{ row['userID'] }}">{{ row['userID'] }}</option>
                                                {% endfor %}
                                            </optgroup>
                                    </select>
                                    </td>
                                    <td>
                                        <input type="submit" value="Read">
                                    </td>
                                </tr>
                            </table>
                        </form>
                    </div>
                </div>
```

[Code Sequence, Procedures/Functions, Procedural Abstraction](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/api/basketball.py): A code sequence is a order of steps written in chronological order. Functions and procedures are a set of code that is made to overcome a specific task and procedural abstraction is our code written in sections that can read the part that it is in.
```
@nba_api.route('/nba')
def nba():
    if len(nba_data) == 0:
        _init_nba()
    id = random.randint(0, len(nba_data)-1)
    nba=nba_data[id]["nba"]
    location=locations[id]
    color=colors[id]
    return render_template("layouts/NBATEAMS.html", nba=nba, location=location, color=color)
```
[OOP, Class, Attribute, Method, Object](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/model.py): OOP stands for object-oriented programming and is used for sorting software design for data, and objects or data. An attribute defines an element, file, or object in a file so it is able to find it easier. A class is a method that is used to set a name for something. A method is a way that code is used to overcome something like an algorithm. Last we can is a variable that is assigned so it is easier to time a different file so it can connect or extend.

![lmao'](https://i.pinimg.com/originals/e3/1a/a8/e31aa853a33537df8fc0004b13b30eba.png)
```

class Users(db.Model):
    # define the Users schema
    userID = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), unique=False, nullable=False)
    email = db.Column(db.String(255), unique=True, nullable=False)
    password = db.Column(db.String(255), unique=False, nullable=False)
    team = db.Column(db.String(255), unique=False, nullable=False)

    # constructor of a User object, initializes of instance variables within object
    def __init__(self, name, email, password, team):
        self.name = name
        self.email = email
        self.password = password
        self.team = team
```
[CRUD](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/app_crud.py): CRUD stands for create, read, update, and delete and is needed for a database to run by creating new data, reading the data, updating the already existing data, and delete the already existing data.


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

[Sort, Search-Linear/Binary](): Search linear/binary is a method that is used to find something in a list. It looks from the middle to the end and can also sort the list. Linear looks in a list until what you are looking for is found. Then Binary will divide until what you are looking for is found.
![lmao'](https://www.geeksforgeeks.org/wp-content/uploads/Binary-Search.png)


```
def binary_search(arr, l, h, x):
 
    if h >= l:
 
        m = (h + l) // 2
 
        
        if arr[m] == x:
            return m
 
     
        elif arr[m] > x:
            return binary_search(arr, l, m - 1, x)
 
        else:
            return binary_search(arr, m + 1, h, x)
 
    else:
        return -1
 
arr = [ 17, 18, 26, 27, 37, 40, 50 ]
x = 18
 
result = binary_search(arr, 0, len(arr)-1, x)
 
if result != -1:
    print("Element exists at this index:", str(result))
else:
    print("Element does not exist in array")
```