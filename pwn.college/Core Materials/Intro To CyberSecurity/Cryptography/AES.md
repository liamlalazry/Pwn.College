hacker@cryptography~aes:/challenge$ ./run
AES Key (hex): 7c611d04500a3832be2a5cf73f955455
Flag Ciphertext (hex): 040e04cf3b593f92153a3fdea5ef7615a1055fbca4fc877889640d008d2c62bf870442803fbd52a2174a8d32eacbd809390d221455d6028f22dcfe7297dde569

from Crypto.Cipher import AES  
ciphertext = bytes.fromhex('040e04cf3b593f92153a3fdea5ef7615a1055fbca4fc877889640d008d2c62bf870442803fbd52a2174a8d32eacbd809390d221455d6028f22dcfe7297dde569')  
key = bytes.fromhex('7c611d04500a3832be2a5cf73f955455')  
cipher = AES.new(key,AES.MODE_ECB)  
plaintext = cipher.decrypt(ciphertext)  
try:  
    print("The message is authentic:", plaintext)  
except ValueError:  
    print("Key incorrect or message corrupted")


pwn.college{Ylq5Ef18qx5dynpwFdIsL1viVc2.QX2czMzwyMwkDM2EzW}\n\x04\x04\x04\x04