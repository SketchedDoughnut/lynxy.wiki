This page details information about the objects and data types Lynxy has.

***

# Objects
**lynxy.Pool.Message**

Parameters:
- content: the data being sent
- created_at: the time at which the object was created on the host machine, set by doing: 
```python
datetime.strftime(datetime.now()`, "%d/%m/%Y, %H:%M:%S")
```

- recieved at: the time at which the object was received on the target machine, set by doing:
```python
datetime.strftime(datetime.now(), "%d/%m/%Y, %H:%M:%S")
```

***

# Data types
Lynxy uses events to trigger functions for when different things happen. Lynxy also attempts to pass inputs to these functions and there is, by default, always only 1 input. Below are example functions for each event.<br>
**Note**: Events can be found in:
```python
lynxy.Constants.Event
```

**ON_CONNECT** <br>
```python
def myFunc(connected: bool) 'True or False depending on state of connection'
```

**ON_MESSAGE**
```python
def myFunc(message: lynxy.Pool.Message) '''A Lynxy Message object'''
```

**ON_CLOSE**
```python
def myFunc(exception: lynxy.Exception.BaseLynxyException) '''Input can also be None'''
```