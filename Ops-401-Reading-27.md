# What is one of the major advantages of the PowerShell Empire?
* One of the major advantages of PowerShell Empire is its extensive set of post-exploitation modules, which enables attackers to maintain control and gather information from compromised systems while evading detection, making it a powerful tool for advanced persistent threats (APTs) and red teaming exercises.
# What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
* APT groups like APT29, APT32, and APT33 have used PowerShell Empire in the "Execution" phase of the Cyber Kill Chain, leveraging its post-exploitation modules for maintaining control and advancing their attacks.
# What are the four main components needed to pull off an attack using PS Empire?
* Listener: This sets up a communication channel for the attacker to interact with compromised systems.
* Stager: A small script or piece of code that initiates the connection to the attacker's listener.
* Agent: This is the payload delivered to the target system, allowing the attacker to gain control and execute commands.
* Module: These are post-exploitation scripts that the attacker can run on the compromised system to perform various tasks and actions.
# Citation:
* https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/
* https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/