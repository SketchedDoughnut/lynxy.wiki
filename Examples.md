# Basic Usage
Here is a basic example for setting up a Lynxy client, as well as some usages.

1. First. we want to set up your client. It is advised to keep the IP the same, but you can change it if you want. As for the port, any port will work but the default one can be used (and is, in some ways, easier).
```python
import lynxy
client = lynxy.Client()
```
If you want to change the port, you can do so like this.
```python
diff_host_info = ('', 12345)
client = lynxy.Client(host=diff_host_info)
```

2. We want to set up events for different things if they happen. These can be helpful for triggering functions when needed. Each function has its respective type to make it easier to understand what is being passed in. More information about types can be found on the page about events. **Please note that events need to be registered before calling `connect()`. Not doing so will lead to unintended behavior.**
```python
@client.event(lynxy.Event.ON_CONNECT)
def my_function(connect_state: boolean):
     print(input)

@client.event(lynxy.Event.ON_MESSAGE)
def my_function(message: lynxy.Message):
     print(message.content)

@client.event(lynxy.Event.ON_DISCONNECT)
def my_function(error: lynxy.Exceptions.LynxyBaseException | None):
     print(error)

@client.event(lynxy.Event.ON_CONN_ATTEMPT):
def my_function(incoming_connection: tuple):
     if incoming_connection == target:
          return True
     return False
```

3. Now, we want to connect to the target machine. For this, we will assume it is another Lynxy client and connect as so. Do note that `connect()` is not a blocking function and code must continue after calling it to keep the program running. An example of this is in the full code example below.
```python
target = ['123.456.78.910', 12345]
lynxy.connect(target)
```

4. In order to send data, we can use the send function. This can send anything, and the data sent will be pickled then encrypted. When data is sent, Lynxy will take that and form it into a `Message` object, setting the `created_at` timestamp to your machines time at the time of sending. The `received_at` is set on the receiving machine before triggering the `ON_MESSAGE` event.
```python
data = 'hello!'
client.send(data)
'''
data -> lynxy.Message 
attributes:
     - created_at
     - received_at
     - content
'''
```

You now have a simple Lynxy client! It can look something like this:
```python
# import lynxy
from src import lynxy

# create our client
host = ('', 56775)
client = lynxy.Client(host=host)

# add our on_connect event
@client.event(lynxy.Event.ON_CONNECT)
def my_function(connect_state: bool):
     print(connect_state)

# add our on_message event
@client.event(lynxy.Event.ON_MESSAGE)
def my_function(message: lynxy.Message):
     print(message.content)

# add our on_close event
@client.event(lynxy.Event.ON_DISCONNECT)
def my_function(error: lynxy.Exceptions.BaseLynxyException| None):
     print(error)

# add our connection attempt event
@client.event(lynxy.Event.ON_CONN_ATTEMPT)
def my_function(potential_target: tuple):
     print('potential target attempted to connect:', potential_target)
     if potential_target == target: 
          return True
     return False

# connect to the other computer using its IP and port
# both clients need to be ready to connect in order for a connection to work
target = ('192.168.86.53', 56776)
input('awaiting connect confirmation:')
client.connect(target)

# send messages, or exit
# loop keeps running as we need to keep the program going
while True:
     to_send = input('->')
     if to_send.lower() == 'exit': 
          break
     sent: lynxy.Message = client.send(to_send)
     print('sent:', sent.content)
client.close()
```