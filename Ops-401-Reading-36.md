# Explain how a cross-site scripting attack works in non-technical terms.
* A cross-site scripting (XSS) attack is like sneaking a hidden message into a website. Imagine leaving a secret note in a book at a library. When someone else reads the book, they unknowingly see your message. Similarly, attackers use vulnerable websites to insert malicious code. When others visit the site, the code runs in their browsers and can steal their information or perform actions on their behalf without them knowing. It's a way to trick websites and users into doing things they shouldn't.
# What are the three types of XSS attacks?
* Stored (Persistent) XSS, Reflected (Non-Persistent) XSS, and DOM-based (Document Object Model) XSS.
# If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
* They can perform malicious actions like stealing sensitive information, hijacking user sessions, delivering malware, or changing content on a website.
# What are some security controls that can be implemented to prevent XSS attacks?
* Input validation, output encoding, and content security policies (CSP), Regularly update and patch software, use web application firewalls (WAFs), and educate users to recognize and avoid suspicious links.

# Citation:
* https://portswigger.net/web-security/cross-site-scripting
* https://www.rapid7.com/globalassets/_pdfs/whitepaperguide/rapid7-tcell-application-security-report.pdf