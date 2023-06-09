# What are the differences between SPAN and TAP?
## Span:
* SPAN is a feature provided by network switches to mirror network traffic from one or more ports to another designated port.
* With SPAN, the switch copies network traffic from specific ports and sends it to a monitoring port. The monitoring port receives a copy of the traffic for analysis without affecting the original traffic flow.
* SPAN relies on the capabilities of the network switch to mirror the traffic, and it may be subject to limitations in terms of the amount of traffic it can handle or potential drops in high-traffic scenarios.
* SPAN: SPAN is typically implemented and configured on network switches. It requires administrative access to the switch to configure the SPAN sessions.
*  SPAN is considered less invasive as it does not disrupt the original traffic flow. It only copies and forwards a copy of the traffic to the monitoring port.
## TAP
* A TAP is a hardware device that provides direct access to network traffic by splitting and forwarding the traffic to monitoring tools. It is designed for non-intrusive monitoring and capturing of network packets.
* TAP: A TAP sits between network devices, splitting the traffic and sending it to separate monitoring devices. It provides full visibility into the network traffic, capturing both incoming and outgoing packets.
* TAP is a passive monitoring method and does not disrupt the network traffic. It provides complete visibility into the network without introducing any latency or affecting the original traffic.
* TAPs are generally more reliable for capturing network traffic since they are purpose-built hardware devices designed specifically for network monitoring. They can handle high traffic volumes without packet loss.
* TAPs are separate hardware devices that are inserted into the network infrastructure. They require physical deployment and may involve connecting additional monitoring tools to capture and analyze the traffic.

# What types of network devices can support network traffic mirroring?
* Managed Switches
* Network TAPs
* Network Packet Brokers
* Virtual Switches
* Network Security Appliances

# How can network traffic mirroring be used for network security?
* Intrusion Detection and Prevention
* Network Monitoring and Analysis
* Malware Analysis and Forensics
* Data Loss Prevention (DLP)
* User Behavior Analysis
* Compliance and Auditing

# Are there any legal or ethical considerations when using network traffic mirroring?
* Privacy Laws and Regulations
* Consent and Disclosure
* Data Protection and Security
* Scope Limitations
* Employee Awareness and Training
* Incident Response and Data Retention

# Citation:
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/
