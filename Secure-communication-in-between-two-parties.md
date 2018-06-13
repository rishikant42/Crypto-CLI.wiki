Let's suppose Alica and Bob want to communicate securely over HTTP protocol. They don't know how to do this. We will try to figure it out.

Alice want to send a file 'hello.txt' to Bob.

## Note: 
* A -----file.txt -----> B, It means file is sending form A to B over HTTP

# Method1: 
```
Alice -----------hello.txt-------------> Bob 
```
It is completely shit approch. Since file is sending without any encryption, anyone can read(or change) the content of this file in mid of transferring.

# Method2 (symmetric encryption):

Now Alice and Bob understand that, Above approach won't work. They decided to use some secret key 'secret.pem' which will allow them to encrypt and decrypt the files.
```
Alice end: encrypt(hello.txt, secret.pem) = cipher.txt

Alice -----------cipher.txt---------------->Bob

Bob end: decrypt(cipher.txt, secret.pem) = hello.txt
```

* This method seems ok but still Its not completely secure. 

* Since both Alice and Bob are using same key, they are trusting on each other that they won't share this 'secret.pem' with anyone. 

* If Bob share this 'secret.pem' with John, then John will also able to read the contents of files. John can misuse later. So we don't want any trust in secure world.

# Method3 (Asymmetric encryption):

Now Alice understand that Bob is cheater, he can share secret-key to other guys. So now they decided to generate a key-pairs for each, this key pairs is know as public-private key pairs.

Both Alice and Bob will share their publickey to whole world.
```
Alice end: Encrypt(hello.txt, BobPubkey) = cipher.txt

Alice -------------cipher.txt-------------> Bob

Bob end: Decrypt(cipher.txt, BobPvtkey) = plain.txt
```

This method seems perfect. Now they can communicate securely without any trust. Really? No.

Still there is one problem, Since publickey is open to everyone, one can use Bob's public key to encrypt the file and send it to Bob and claim himself as Alice, this problem is know indentity problem.

Bob is not sure that encrypted file is sent by Alice. This is identity problem. It can be solve by digital signature

# Method4 (Asymmetric encryption + sign):

Now Alice have to sign the file so that Bob can later verify the signature.


```
Alice End: Encrypt(hello.txt, BobPubkey) = cipher.txt

           Sign(cipher.txt, AlicePvtkey) = signcipher.txt


Alice ---------------signcipher.txt---------->Bob


Bob end: SingVerify(signcipher.txt, AlicePubkey) = cipher.txt

         Decrypt(cipher.txt, BobPubkey) = hello.txt

```
That's how Bob and Alice communicate securely. 

### Note:
In the real world, we usually the hash the data before to sign. Hash function can convert an arbitrary input into a fixed length value, which is usually much shorter. This saves time since hashing is much faster than signing.
