# Lab-Exercise-14---Hash-Algorithm

AIM:

To implement HASH ALGORITHM

ALGORITHM:

1.Hash Algorithm is used to convert input data (message) into a fixed-size string, typically a hash value, which uniquely represents the original data.

2.Initialization: Choose a hash function ( H ) (e.g., SHA-256, MD5, etc.). The message ( M ) to be hashed is input.

3.Message Preprocessing: Break the message ( M ) into fixed-size blocks. If necessary, pad the message to make it compatible with the block size required by the hash function. For example, in SHA-256, the message is padded to ensure that its length is a multiple of 512 bits.

4.Hash Calculation: Process the message block by block, applying the hash function ( H ) iteratively to produce an intermediate hash value. For SHA-256, each block is processed through a series of logical operations, bitwise manipulations, and modular additions.

5.Output: After all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256). The resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.

6.Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value

PROGRAM:
~~~
import hashlib
message = input("Enter the message: ")
data = message.encode()
hash_object = hashlib.sha512(data)
print("Original Message:", message)
print("Hash Value:", hash_object.hexdigest())
~~~

OUTPUT:

OUTPUT BIT : SHA512


<img width="833" height="117" alt="Screenshot 2026-12-04 190211" src="https://github.com/user-attachments/assets/2aed029b-b517-4c00-a1a4-cecd4a386867" />

 
OUTPUT BIT: SHA256

<img width="777" height="93" alt="Screenshot 2026-12-04 190217" src="https://github.com/user-attachments/assets/5bb2b3fb-2b80-4440-b8ce-87018fb9033a" />

RESULT:

The program is executed successfully.
