# You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
To preserve the three elements of the CIA triad (Confidentiality, Integrity, and Availability) for the company's file server, I would implement the following measures:

* Confidentiality: I would enforce strict access controls by implementing user authentication mechanisms, role-based access controls, and encryption techniques to ensure that only authorized individuals can access sensitive files.

* Integrity: I would implement data integrity checks, such as checksums or digital signatures, to detect and prevent unauthorized modifications to the files. Regular backups and version control mechanisms would also be implemented to protect against accidental data loss or corruption.

* Availability: I would ensure high availability of the file server by implementing redundant hardware, backup power supplies, and a robust network infrastructure. Additionally, I would establish proactive monitoring and alerting systems to promptly address any issues that could impact the availability of the server.
# Explain how hashing verifies data integrity using non-technical terms.
Hashing verifies data integrity by using a non-technical process that acts like a digital fingerprint. Imagine you have a box with a valuable item inside, and you want to ensure it stays intact during transit. You take a picture of the item, and you convert that picture into a unique code, like a secret password. This code is called a hash. Now, whenever you want to check if the item is still intact, you take another picture and generate a new hash. If the new hash matches the original one, it means the item hasn't been tampered with. Just like fingerprints uniquely identify people, hashes uniquely identify data and help us ensure its integrity.
# How is hashing and encryption different?
Hashing verifies data integrity by generating a unique hash value from input data, ensuring it hasn't been tampered with. Hashing is one-way and irreversible.
Encryption protects data confidentiality by transforming it into unreadable ciphertext using encryption algorithms and keys. Encryption is reversible with the proper decryption key.
Hashing focuses on data integrity, providing unique identifiers, while encryption emphasizes data confidentiality, preventing unauthorized access.
Hashing produces fixed-length hash values, while encryption generates ciphertext.
Hashing verifies, encryption secures.

# Citation:
* https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet
* https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/