# Basic Usage
Here is a basic example for setting up a Lynxy client, as well as some usages.

1. First. we want to set up your client. It is advised to keep the IP the same, but you can change it if you want. As for the port, any port will work but the default one can be used (and is, in some ways, easier). In this example, `bind` is set to `True`, but you don't have to manually set it as it is `True` by default. the `bind` input dictates whether Lynxy will bind to your IP address and port on instantiation of the Lynxy class or when `connect()` is called.
```python
import lynxy
client = lynxy.Lynxy(bind=True)
```
If you want to change the port, you can do so like this.
```python
diff_host_info = ('', 12345)
client = lynxy.Lynxy(bind=True, host=diff_host_info)
```

2. We want to set up events for different things if they happen. These can be helpful for triggering functions when needed. Each function has its respective type to make it easier to understand what is being passed in. More information about types can be found on the page about events. **Please note that events need to be registered before calling `client.connect()`. Not doing so will lead to unintended behavior.**
```python
@client.event(lynxy.Event.ON_CONNECT)
def my_function(connect_state: boolean):
     print(input)

@client.event(lynxy.Event.ON_MESSAGE)
def my_function(message: lynxy.Message):
     print(message.content)

@client.event(lynxy.Event.ON_CLOSE)
def my_function(error: Exception| None):
     print(error)
```

3. Now, we want to connect to the target machine. For this, we will assume it is another Lynxy client and connect as so. Do note that `connect()` is not a blocking function and code must continue after calling it to keep the program running. An example of this is in the full code example below.
```python
target = ['123.456.78.910', 12345]
lynxy.connect(target)
```

4. In order to send data, we can use the send function. This can send anything, and the data sent will be pickled then encrypted. When data is sent, Lynxy will take that and form it into a `lynxy.Message` object, setting the `created_at` timestamp to your machines time at the time of sending. The `recieved_at` is set on the recieving machine before triggering the `ON_MESSAGE` event.
```python
data = 'hello!'
client.send(data)
'''
data -> lynxy.Message 
attributes:
     - created_at
     - recieved_at
     - content
'''
```

You now have a simple Lynxy client! It can look something like this:
```python
# import lynxy
import lynxy

# create our client
client = lynxy.Lynxy(bind=True)

# add our on_connect event
@client.event(lynxy.Event.ON_CONNECT)
def my_function(connect_state: boolean):
     print(input)

# add our on_message event
@client.event(lynxy.Event.ON_MESSAGE)
def my_function(message: lynxy.Message):
     print(message.content)

# add our on_close event
@client.event(lynxy.Event.ON_CLOSE)
def my_function(error: Exception| None):
     print(error)

# connect to the other computer using its IP and port
target = ['123.456.78.910', 12345]
lynxy.connect(target)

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