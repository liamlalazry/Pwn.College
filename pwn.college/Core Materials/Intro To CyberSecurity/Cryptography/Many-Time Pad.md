Taking input + result = key 
Taking cipher + key = flag

![[Pasted image 20260704114835.png]]hacker@cryptography~many-time-pad:~$ cd /challenge
hacker@cryptography~many-time-pad:/challenge$ ls
DESCRIPTION.md  run
hacker@cryptography~many-time-pad:/challenge$ ./run
Flag Ciphertext (hex): 9ccda6e17b06d20959e75678213e4ef399c7af64b53a2e65df73a4eaa16d4164d3e56afdca44a5f796ed238e7a1b376babcf25e1fdb78304b2fe17cf
Plaintext (hex): ^CTraceback (most recent call last):
  File "./run", line 14, in <module>
    plaintext = bytes.fromhex(input("Plaintext (hex): "))
KeyboardInterrupt

hacker@cryptography~many-time-pad:/challenge$ cat run
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Random import get_random_bytes
from Crypto.Util.strxor import strxor

flag = open("/flag", "rb").read()

key = get_random_bytes(256)
ciphertext = strxor(flag, key[:len(flag)])

print(f"Flag Ciphertext (hex): {ciphertext.hex()}")

while True:
    plaintext = bytes.fromhex(input("Plaintext (hex): "))
    ciphertext = strxor(plaintext, key[:len(plaintext)])
    print(f"Ciphertext (hex): {ciphertext.hex()}")
hacker@cryptography~many-time-pad:/challenge$ ./run
Flag Ciphertext (hex): e8987f4ffd7e1c177d8914a9550099e4619b2c5833f33315a2cee8516489a75b8709c86602e3f1447f9f7be738122a6a8d1cc4fe0a8cbccbed70ccac
Plaintext (hex): e8987f4ffd7e1c177d8914a9550099e4619b2c5833f33315a2cee8516489a75b8709c86602e3f1447f9f7be738122a6a8d1cc4fe0a8cbccbed70ccac
Ciphertext (hex): 70776e2e636f6c6c6567657b45307a307a355a694f5159754273467a6f74577366765a35362d612e515831637a4d7a77794d776b444d32457a577d0a
Plaintext (hex):  


