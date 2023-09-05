# Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
* Pass-the-Hash (PtH)
* Pass-the-Ticket (PtT)
* Overpass-the-Hash
* Pass-the-Key
* Pass-the-Certificate
* Pass-the-Token (PtT) 
1. Pass-the-Hash (PtH): Extracts hashed credentials from memory, allowing attackers to authenticate to systems without knowing the actual password.
1. Pass-the-Ticket (PtT): Steals Kerberos tickets from memory, enabling attackers to impersonate users and gain unauthorized access to resources.
# What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
1. **Credential Hardening**:
   - Use strong, unique passwords and consider implementing a policy of frequent password changes. This makes it harder for attackers to obtain usable credentials.
   - Implement two-factor authentication (2FA) to add an extra layer of security beyond passwords, making it more challenging for attackers to compromise accounts even if they obtain credentials.

2. **Limit Privileges and Credential Access**:
   - Employ the principle of least privilege (PoLP) to ensure users have only the permissions necessary to perform their roles, reducing the potential impact of credential theft.
   - Use Credential Guard (available in Windows) to protect NTLM and Kerberos credentials, making it difficult for Mimikatz to extract them from memory.

3. **Security Monitoring and Anomaly Detection**:
   - Implement comprehensive logging and monitoring to detect suspicious activities and potential credential theft.
   - Set up alerting systems to notify administrators of any unusual or unauthorized access attempts, allowing for rapid response.

4. **Regular Patching and Updating**:
   - Keep all systems, applications, and security software up to date with the latest patches and updates to mitigate known vulnerabilities.
   - Periodically review and update security configurations and policies to address emerging threats and enhance overall security.
# Citation:
* https://www.varonis.com/blog/what-is-mimikatz/
