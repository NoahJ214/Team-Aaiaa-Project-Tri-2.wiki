**Vocab Competency**
-------------------



Binary/Hexadecimal, Bit, Nibble, Byte

Data, Data Abstraction:

Lossless/Lossy Compression

Metadata

Computer Network, Parallel/Distributed computing


[Protocol, TCP/IP, HTTP,](aaiaa.crabdance.com) --> Deployed Website shows HTTP + Protocol use 

[GET, POST](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/main.py) 

```
@app.route('/ritvik/', methods=['GET', 'POST'])
def Ritvik():
    return render_template("ritvik.html")

```

[Library, Dependencies, Import](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/app_crud.py)
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests

from crud.model import Users
```

[Web API, REST, FETCH, Async, Request, Response](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/api/basketball.py)
```
if request.form:
        po = Users(
            request.form.get("name"),
            request.form.get("email"),
            request.form.get("password"),
            request.form.get("team")
        )
        po.create()

req = request.get_json()
    term = req['term']
    response = make_response(jsonify(users_ilike(term)), 200)
    return response
```

[Blueprints](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/api/basketball.py) 

``` 
nba_api = Blueprint('api', __name__,
                    url_prefix='/nba_api',
                    template_folder='templates',
                    static_folder='static', static_url_path='static/nba_api')
```

[MVC](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/templates/crud/crud.html)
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

[Code Sequence, Procedures/Functions, Procedural Abstraction]()

OOP, Class, Attribute, Method, Object

[CRUD](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/blob/main/crud/app_crud.py)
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

[Sort, Search-Linear/Binary]
