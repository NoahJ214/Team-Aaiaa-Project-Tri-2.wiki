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

[Data, Data Abstraction](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/templates/crud/search.html): Data Abstraction takes already existing data which is information for example an a database and abstracting it from there then putting it else where.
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

[Lossless/Lossy Compression](): Lossless compression means that the number of digital storage is reduced and the original data is reconstructed and Lossy compression has the same thing happen but just this time the data is not reconstructed.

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
[Metadata](): Metadata takes a set of already existing data and gives more information and data on that original piece of data.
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

![lmao'](data:image/png;base64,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)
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

[Sort, Search-Linear/Binary](): Search linear/binary is a method that is used to find something in a list. It looks from the start to the end and can also sort the list.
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
 
arr = [ 17, 18, 26, 27, 40, 50 ]
x = 10
 
result = binary_search(arr, 0, len(arr)-1, x)
 
if result != -1:
    print("Element exists at this index:", str(result))
else:
    print("Element does not exist in array")
```