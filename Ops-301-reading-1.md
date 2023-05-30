# What does “OSI” stand for?
Open System Interconnection.
# List the 7 layers of the OSI model and what each one is responsible for.
1. Physical layer- Deals with physical connections and electrical signals that allows devices to communicate. Responsible for sending and receiving raw data (bits) over cable or wireless network. 
1. Data link layer- Takes raw data from the physical layer and transforms it into smaller chunks (frames). Checks for errors and makes sure data is sent accurately between two devices.
1. Network layer- Manages the route for data to travel across different networks. Uses the IP address to direct data from one device to another. 
1. Transport layer- Takes data from the Network layer and breaks it into smaller pieces called segments. It makes sure the segments are sent in the right order without any errors or missing parts. 
1. Session layer- Helps establish and maintain communication sessions between different devices. Manages start, end, and synchronization of conversations. 
1. Presentation layer- It takes care of translating and formatting data in a way that different devices can understand. It handles encryption, compression, and converting data into a readable format.
1. Application layer- Where we interact with the network. It allows us to send emails, browse the web, and play video games as examples. 
Distinguish which layers are the “hardware layers”, and which layers are the “software layers”.
The physical and data link layers are hardware layers because they deal with physical connections and signals. The rest of the layers are software layers because they handle logical addressing, data management, and software applications.
How can the OSI model be used in troubleshooting?
You can identify the layer having issues, You can narrow the problem down once you find the layer, you can eliminate layers by understanding OSI, you can collaborate with other technicians and admins, and you can isolate a problem. 

# What is Wireshark? # 
This is an application that lets you see messages that travel throughout a network. It can help technicians solve problems and understand how data is moves around.
# What is a packet?
This is a small package of information sent over a network. It helps in dividing and organizing information making it easier to send and receive data between computers. 
# What 3 high-level things does Wireshark accomplish? 
* Packet capture
* Protocol analysis 
* Troubleshooting and Network Optimization 
# How could these be used for nefarious purposes? 
* Unauthorized access
* Network intrusion 
* Espionage and Surveillance
# For benevolent purposes?
* Network Security
* Network Troubleshooting
* Performance Optimization

# Citation: 
* https://www.geeksforgeeks.org/layers-of-osi-model/
* https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it