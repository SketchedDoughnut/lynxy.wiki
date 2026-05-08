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
**lynxy.Pool.Message** <br>
inputs:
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

# Class Methods

**get_host -> tuple[str, int]**: Gets the IP address and port of the host machine.

returns: `tuple[str, int]` IP address and port pair.



**get_actual_target -> tuple[str, int]**: Gets the most recent IP address and port of the other machine, which can change during usage.

returns: `tuple[str, int]` IP address and port pair.



**config_heartbeat -> None**: Sets the heartbeat settings for maintaining a connection even if the client is not sending any data. <br>

inputs:
- `inactive delay: int = 60`: how long to wait without a message from the other machine before probing.
- `probe_interval: int = 10`: how long to wait between each heartbeat probe.
- `probe_count: int = 5`: how many probes to send before terminating a connection due to no response.
     - **note**: on Windows machines `probe_count` is decided for you.

returns: `None`

**set_connection -> None**: Sets how Lynxy will respond to the connection being closed. <br>

inputs:
- `connection_type: Constants.ConnectionType`: Type type of closing event, which can be any of the following:
     - `ConnectionType.EVENT`: Will trigger `EVENT.ON_CLOSE`. This is the default behavior.
     - `ConnectionType.ERROR`: Will raise an error that occurs on disconnect (whether graceful or not).
     - `ConnectionType.NONE`: Will not do anything when a disconnect occurs.

raises:
- `TypeError`: if an invalid ConnectionType (not `Constants.ConnectionType` is used).

returns: `None`

**connect: Function**: Connects to the target machine. Also automatically runs the recv function unless specified otherwise. Uses RSA assymetrical encryption keys to exchange a 128-bit AES encryption key which is used for main data encryption.

**close: Function**: Closes the connection to the target machine.

**send: Function**: Sends data of any size to the target machine, encrypted with the 128-bit AES encryption key.

**recv: Function**: Starts the background thread for recieving data.

**start_logging: Function**: Starts the logger which writes to a local file.

***

# Decorators
**event: Decorator**: Used as a decorator to set up functions to be triggered when events happen. Needs to be called on as a decorator function in order to configure what event you are subscribing to.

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