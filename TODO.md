# Client
Everything to be used for Lynxy is within the `Lynxy` class instance:
```python
inst = Lynxy()
```
Additional information can be found within the `_comm`, `sec` and `parser` classes.
```python
inst.__comm # for all communication
inst._comm.parser # for parser
inst._comm.sec # for encryption
```

***

# Objects
**lynxy.Pool.Message**

Parameters:
- `content`: the data being sent
- `created_at`: the time at which the object was created on the host machine, set by doing: 
```python
datetime.strftime(datetime.now()`, "%d/%m/%Y, %H:%M:%S")
```
- `recieved at`: the time at which the object was received on the target machine, set by doing:
```python
datetime.strftime(datetime.now(), "%d/%m/%Y, %H:%M:%S")
```

***

# Events
Lynxy uses events to trigger functions for when different things happen. Lynxy also attempts to pass inputs to these functions and there is, by default, always only 1 input. Below are example functions for each event.<br>
**Note**: Events can be found in `lynxy.Constants.Event`.


**ON_CONNECT** <br>
- `connected: bool`, `True` or `False` depending on the state of the connection attempts.
```python 
def myFunc(connected: bool)
```

**ON_MESSAGE**
- `message: lynxy.Pool.Message`, a Lynxy Message Object containing message data.
```python
def myFunc(message: lynxy.Pool.Message)
```

**ON_CLOSE**
- `exception: lynxy.Exceptions.BaseLynxyException`, an exception from Lynxy (can also be `None`).
```python
def myFunc(exception: lynxy.Exceptions.BaseLynxyException)
```