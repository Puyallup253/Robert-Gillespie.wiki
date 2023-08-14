# Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
*  Hackers might want to clear log files on a computer they've attacked to hide their tracks and make it harder for people to figure out what they did and who they are.
# What are three methods by which you can clear logs in a Windows system?
* Manual Deletion: Attackers with administrative access might manually delete log files from the system. They could access the Event Viewer or log directories and delete the log files to remove any evidence of their activities.
* Using Built-in Tools: Windows provides command-line tools like "wevtutil" that can be used to clear specific event logs or even all logs at once. Attackers might run commands like "wevtutil cl" to clear logs.
* Malware or Tools: Attackers might use malicious software or tools designed to clear logs automatically. These tools could be part of a larger attack toolkit and might have capabilities to erase logs and other evidence to cover their tracks.
# What are the four steps in the process of covering your tracks?
* Evasion: Attackers might use techniques to avoid detection by security measures, such as using encryption to hide communication or utilizing obfuscation to make their code or activities harder to analyze.
* Data Removal: Attackers may delete or alter logs, event records, and other digital footprints that could reveal their actions. This can make it difficult for investigators to trace their activities.
* Credential Cleanup: Attackers might remove any traces of stolen credentials or authentication tokens to prevent the victim from realizing the compromise and changing passwords.
* Backdoor Closure: If the attacker established a backdoor or unauthorized access point, they might remove or disable it to prevent future access by other malicious actors or security professionals.
# Citation: 
* https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/
* https://csrc.nist.gov/publications/detail/sp/800-154/draft#pubs-abstract-header 
