This page details the methods within Lynxy. Note that the information here is brief, and additionaly information can be found from looking at the method descriptions in the code file themselves. <br>
**Note**: More can be found within the `_comm` class, such as the encryption and parsing handlers:
```python
Lynxy().__comm # for comm
Lynxy()._comm.parser # for parser
Lynxy()._comm.sec # for encryption
```

***

# Classes
**Lynxy** : The Lynxy class instance.
***

# Methods
**get_host**: Gets host information of host machine.

**get_actual_target: Function**: Gets the actual target information, which depending on variables during connecting can have a different port than the initial one used for connecting.

**config_heartbeat: Function**: Sets the heartbeat settings for maintaining a connection even if the client is not sending any data.

**set_connection: Function**: Sets how Lynxy will manage the connection closing when it occurs, regardless of if it is an intendec closure or not.

**connect: Function**: Connects to the target machine. Also automatically runs the recv function unless specified otherwise. Uses RSA assymetrical encryption keys to exchange a 128-bit AES encryption key which is used for main data encryption.

**close: Function**: Closes the connection to the target machine.

**send: Function**: Sends data of any size to the target machine, encrypted with the 128-bit AES encryption key.

**recv: Function**: Starts the background thread for recieving data.

**start_logging: Function**: Starts the logger which writes to a local file.

***

# Decorators
**event: Decorator**: Used as a decorator to set up functions to be triggered when events happen. Needs to be called on as a decorator function in order to configure what event you are subscribing to.