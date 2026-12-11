# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
```
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
All commands related to Network configuration which includes how to switch to privilege mode
and normal mode and how to configure router interface and how to save this configuration to
flash memory or permanent memory.
This commands includes
• Configuring the Router commands
• General Commands to configure network
• Privileged Mode commands of a router 
• Router Processes & Statistics
• IP Commands
• Other IP Commands e.g. show ip route etc.
```
### Server Program

```
import socket

# Create server socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind IP address and port
server.bind(('127.0.0.1', 12345))

# Listen for client
server.listen(1)
print("Server is waiting for client...")

# Accept connection
conn, addr = server.accept()
print("Connected to:", addr)

# Receive message
data = conn.recv(1024).decode()
print("Message from client:", data)

# Send response
response = "Message received successfully!"
conn.send(response.encode())

# Close connection
conn.close()
server.close()

```
### Client Program
```

import socket

# Create client socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to server
client.connect(('127.0.0.1', 12345))

# Send message
message = input("Enter a message: ")
client.send(message.encode())

# Receive response
response = client.recv(1024).decode()
print("Server response:", response)

# Close connection
client.close()
```

## Output

<img width="757" height="255" alt="image" src="https://github.com/user-attachments/assets/4717e141-00ab-48ee-9a2a-beacf6ac37b0" />
<img width="752" height="267" alt="image" src="https://github.com/user-attachments/assets/d1111767-dbf5-47ba-aba4-07a29efb7381" />

## Result
Thus Execution of Network commands Performed 
