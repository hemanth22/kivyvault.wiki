Welcome to the kivyvault wiki!


# Welcome to the kivyvault wiki!

## requirements.txt
```shell
python -m pip install kivy requests fastapi uvicorn blowfish pycryptodome pycryptodomex
```

## How to run the vault program

```
python main.py
```

## How to encrypt

__main.py__
```python
from fastapi import FastAPI
from Cryptodome.Cipher import Blowfish
from Cryptodome.Util.Padding import pad, unpad
from base64 import b64encode, b64decode
import os
import uvicorn

app = FastAPI()

# Replace 'your_secret_key' with your own secret key
# additional test
secret_key = b'bitroid'
bf = Blowfish.new(secret_key, Blowfish.MODE_ECB)

@app.post("/encrypt_password")
def encrypt_password(password: str):
    plaintext = password.encode('utf-8')
    padded_plaintext = pad(plaintext, Blowfish.block_size)
    cipher_text = bf.encrypt(padded_plaintext).hex()
    return {"encrypted_password": cipher_text}

@app.post("/decrypt_password")
def decrypt_password(encrypted_password: str):
    cipher_text = bytes.fromhex(encrypted_password)
    decrypted_text = bf.decrypt(cipher_text)
    unpadded_text = unpad(decrypted_text, Blowfish.block_size).decode('utf-8')
    return {"decrypted_password": unpadded_text}


if __name__ == "__main__":
    pid = str(os.getpid())
    pidfile = "./uvicorn.pid"
    with open(pidfile, "w") as f:
        f.write(pid)

    uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=True)
```

## Requirements to run above encryption / decryption

```bash
python -m pip install fastapi uvicorn blowfish pycryptodome pycryptodomex
```

## How to run encryption python program

```shell
python main.py
```