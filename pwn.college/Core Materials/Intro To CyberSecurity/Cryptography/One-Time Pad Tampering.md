hacker@cryptography~one-time-pad-tampering:/challenge$ cat dispatcher
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Util.strxor import strxor

key = open("/challenge/.key", "rb").read()
ciphertext = strxor(b"sleep", key[:5])

print(f"TASK: {ciphertext.hex()}")
hacker@cryptography~one-time-pad-tampering:/challenge$ cat worker
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Util.strxor import strxor

import time
import sys

key = open("/challenge/.key", "rb").read()

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    cipher_len = min(len(data), len(key))
    plaintext = strxor(data[:cipher_len], key[:cipher_len])

    print(f"Hex of plaintext: {plaintext.hex()}")
    print(f"Received command: {plaintext}")
    if plaintext == b"sleep":
        print("Sleeping!")
        time.sleep(1)
    elif plaintext == b"flag!":
        print("Victory! Your flag:")
        print(open("/flag").read())
    else:
        print("Unknown command!")
hacker@cryptography~one-time-pad-tampering:/challenge$ ./dispatcher 
TASK: 941bf28885
hacker@cryptography~one-time-pad-tampering:/challenge$ ./worker
TASK: 811bf68ad4
Hex of plaintext: 666c616721
Received command: b'flag!'
Victory! Your flag:
pwn.college{Usv9RUGCaWgBeVhiyT5C8taq0w3.01M3kjNxwyMwkDM2EzW}

