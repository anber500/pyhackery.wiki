Welcome to the pyhackery wiki!

## Labs
in reverse order: 
```
geek reference eg -> list(reverse(sorted(['r','a','c','e','c','a','r'])))
```

#### 2 really good docker references - just for whenever you want to explore this
And the dude uses python in his examples... which makes it twice as cool 
* [Learn Docker in 12 Minutes - Jake Wright](https://www.youtube.com/watch?v=YFl2mCHdv24)
* [Docker Compose in 12 Minutes - Jake Wright](https://www.youtube.com/watch?v=lwBOSo5nhlE)

Maybe something for later later later
* [Kubernetes for Beginners - Docker Introduction](https://www.youtube.com/watch?v=rmf04ylI2K0)
---
### Lab 4

---
### Lab 3  (31 July)
Find some data that interests you on the web. See if you can access the data with the requests library or see if there is a python library built for it. eg the yahoo finance library. 
Also have a look at Flask. See if you can make a teenie tiny website/api

#### links
* Flask https://flask.palletsprojects.com/en/1.1.x/quickstart/ 
* Docker Hub https://hub.docker.com/
* [Mike's Guides to Learning Boto3 Volume 1: Amazon AWS Connectivity and Basic VPC Networking](https://www.amazon.com/dp/B01N5RCC3V)
* WikiNewZealand : https://github.com/WikiNewZealand/new-zealand-data
* https://www.kaggle.com/

---

> Just discovered this today about PyCharm. One of the things that bugs me is if an editor wont let me zoom the font size when you want it. In Pycharm its an editor setting you check to activate: https://www.jetbrains.com/help/pycharm-edu/zooming-in-the-editor.html
  
---

### Lab 2
Think we'll look at some basic data structures and maybe some python oop basics. Then we can work out how we use some of that stuff in relation to some sqlite shenanigans and maybe some web request stuff for fun as well. Stand by.
We'll look at `[ Lists [], Dictionaries {}, classes, the 'with' statement (like using in dotnet), and some other stuff ]` see what i did there with the square brackets? 

jsonplaceholder is a handy dandy website for reading dummy json data via a web request. Head here and scroll down to check out the resources you can access - https://jsonplaceholder.typicode.com/.

Lab Task 1: See if you can fetch some of the fakey data by using the 'requests' python library. So you'll have to pip install requests into your virtualenv and then do something like

```
import requests

def fetch_something_from_dummy_api():
   response = requests.get(some_url)
   print(response.status_code) # i think
   data = response.json()

   # then do something with the data - start by dumping it to screen OR even save it to file
   # remember the json package also has a json.dump(an-open-file, data) method 

fetch_something_from_dummy_api()

```

Lab 2 Part 2:
See if you can use a list comprehension to filter your request results  
```
res = [ some_selector(item) for item in data if some_condition(item)] 
``` 
where selector and filter are something like this

```
def some_selector(item):
   return {
       "key1": item["key1"],
       "key2": item["key2"].upper()
   }

def some_filter(item):
   return item["key3"].startswith("waggagwagga")

```

something(s) for later: 
* https://realpython.com/flask-google-login/
* https://www.pygame.org/docs/tut/newbieguide.html

---

### Lab 1 
Create a python module somewhere in your project 

1) Add one method that takes one argument 'filepath' and prints the contents of the given file to screen

##### hints: 
* use a text file you can edit to make life easy
* have a look at the builtin python function 'open'

if that text file has multiple lines, see of you can loop over the file and print each line individually

you can declare and call your method like this if you want 

```
import whateveryouneed

def do_this():
   print('hi')

do_this()
```

run that crazy python module you just created and be amazed.
You can probably run it directly inside pycharm or you could do it from the command line from the root folder like this for eg `python -m playground.micahj.scratchpad` 

see how the namespacing corresponds to the folder structure below:

```
.
├── README.md
├── docs
│   └── iamadoc.md
├── **playground**
│   ├── __init__.py
│   ├── **micahj**
│   │   ├── __init__.py
│   │   └── **scratchpad**.py
│   └── paths.py
├── pyhackery
│   ├── __init__.py
│   ├── awesomeness
│   │   ├── __init__.py
│   │   └── awesome.py
│   ├── hack.py
│   └── webapi.py
├── requirements.txt
└── tests
    └── test_stuff.py

6 directories, 13 files
```

2) Also see if you can add a method that takes a 'folder path' as an argument and lists the contents of that directory  
(hint : you will want to import the os and os.path modules which give you loads of features around the operating system)  