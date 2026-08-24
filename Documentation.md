# Client

Everything to be used for Lynxy is within the `Client` class instance:
```python
import lynxy
inst = lynxy.Client()
```
inputs:
- `host: tuple[str, int] = ('',  56744)`: the host machine IP address and port.

returns: `None`



Additional information can be found within the `_comm`, `sec` and `parser` classes.
```python
inst._comm # for all communication
inst._comm.parser # for parser
inst._comm.sec # for encryption
```



***



# Objects

**lynxy.Message** <br>
inputs:
- `content`: the data being sent
- `created_at`: the time at which the object was created on the host machine, set by doing: 
```python
datetime.strftime(datetime.now()`, "%d/%m/%Y, %H:%M:%S")
```
- `received_at`: the time at which the object was received on the target machine, set by doing:
```python
datetime.strftime(datetime.now(), "%d/%m/%Y, %H:%M:%S")
```



***



# Class Methods

**get_host -> tuple[str, int]**: Gets the IP address and port of the host machine.

returns: `tuple[str, int]` IP address and port pair.

---

**get_actual_target -> tuple[str, int]**: Gets the most recent IP address and port of the other machine, which can change during usage.

returns: `tuple[str, int]` IP address and port pair.

---

**config_heartbeat -> None**: Sets the heartbeat settings for maintaining a connection even if the client is not sending any data. <br>

inputs:
- `inactive delay: int = 60`: how long to wait without a message from the other machine before probing.
- `probe_interval: int = 10`: how long to wait between each heartbeat probe.
- `probe_count: int = 5`: how many probes to send before terminating a connection due to no response.
     - **note**: on Windows machines `probe_count` is decided for you.

returns: `None`

---

**set_connection -> None**: Sets how Lynxy will respond to the connection being closed. <br>

inputs:
- `connection_type: lynxy.ConnectionType`: Type type of closing event, which can be any of the following:
     - `ConnectionType.EVENT`: Will trigger `EVENT.ON_CLOSE`. This is the default behavior.
     - `ConnectionType.ERROR`: Will raise an error that occurs on disconnect (whether graceful or not).
     - `ConnectionType.NONE`: Will not do anything when a disconnect occurs.

raises:
- `TypeError` if an invalid ConnectionType (not `ConnectionType` is used).

returns: `None`

---

**connect -> bool**: Connects to the other machine.

inputs:
- `target: tuple[str, int]`: the IP address and port pair of the other machine.
- `start_recv: bool = True`: whether to start the thread to receive messages or not.
- `timeout: int = 10`: how long to wait for each attempt to connect to the other client.
- `attempts: int = 6`: how many attempts to make to connect to the other client.
- `connection_bias: lynxy.ConnectionBias = lynxy.ConnectionBias.NONE`: The bias the client has when connecting to the other client. A client can either be a leader or a follower, which decides who sends data first during the handshake. By default this is figured out automatically, but preferences can be set with this parameter.

raises: 
- `lynxy.Exceptions.ConnectionFailedError` if connection role IDs are equal, or UDP / TCP connection fails.
- `lynxy.Exceptions.TargetUnavailableError` if the target machine is not ready for a connection.

returns: `bool` whether the connection succeeded or not.

---

**close -> None**: Closes the connection with the target machine, after all information is sent / received.

inputs:
- `force: bool = False`: will force the connection closed regardless of if all data is sent.

raises: error when `ConnectionType` is set to `ConnectionType.ERROR`.

returns: `None`

---

**send -> None**: Sends data to the target machine.

inputs:
- `data: any`: the data you want to send, which can be any type.
- `ignore_errors: bool = False`: whether to ignore errors when sending or not.
- `lock_timeout: float = 10.0`: how long to wait when sending a message before timing out and raising an error.

raises: 
- `Lynxy.Exceptions.EmptyDataError` if sent data is empty
- `Lynxy.Exceptions.ClientNotConnected` if your client is not connected to the other machine
- `Lynxy.Exceptions.SendingTimeoutError` if your client can not send data after waiting for the lock to be released (trigger after `lock_timeout` time has passed).

returns: `lynxy.Message` the sent message object.

---

**recv -> None**: Starts the background thread for receiving data. This is also called by the `connect()` function if `start_recv` is `True`.

returns: `None`

---



***



# Decorators

**event**: Used as a decorator to set up functions to be triggered when events happen. Needs to be called on as a decorator function in order to configure what event you are subscribing to.
```python
import lynxy
# create our instance
inst = lynxy.Client()

# an example with the ON_MESSAGE event
@inst.event(lynxy.Event.ON_MESSAGE)
def on_message(message: lynxy.Message):
     # blah blah blah
```



***



# Events

Lynxy uses events to trigger functions for when different things happen. Lynxy also attempts to pass inputs to these functions and there is, by default, always at least one input. Below are example functions for each event.<br>
**Note**: Events can be found in `lynxy.Event`.


**ON_CONNECT** <br>
- `connected: bool`, `True` or `False` depending on the state of the connection attempts.
```python 
def myFunc(connected: bool)
```

**ON_MESSAGE**
- `message: lynxy.Message`, a Lynxy Message Object containing message data.
```python
def myFunc(message: lynxy.Message)
```

**ON_DISCONNECT**
- `exception: lynxy.Exceptions.BaseLynxyException`, an exception from Lynxy (can also be `None`).
```python
def myFunc(exception: lynxy.Exceptions.BaseLynxyException)
```

**ON_CONN_ATTEMPT**
- `potential_target: tuple[str, int]`, the potential target IP / port that is trying to connect to your client. Your callback MUST return True or False, depending on if it allows the connection. If no callback is created, it will reject any connecton attempt that is not the target passed in to `client.connect()`.
```python
def myFunc(potential_target: tuple: [str, int])
```