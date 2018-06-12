# Welcome to the Crypto-CLI wiki!

## Cryptography:
It is the practice and study of techniques for secure communication in the presence of third parties called adversaries.

## Cryptographic hashing
A cryptographic hash function is a function which takes an input (or 'message') and returns a fixed-size alphanumeric string. The string is called the hash value, message digest or digest.

### Properties of hash function

* It is easy to calculate of hash of any given data.
* It is extremely difficult to calculate an alphanumeric string that has a given hash.
* It is extremely unlikely that two slightly different messages will have the same hash. (Collision resistant)

## Encryption
It is a method to convert plain-text into cipher-text. Cipher-text is not human readable.

## Decryption
It is a method to convert cipher-text into plain-text.

### Types of Encryption/Decryption
* Symmetric encryption/decryption: In this method same cryptographic keys is used for both encryption of plaintext and decryption of ciphertext.

* Asymmetric encryption/decryption: In this method, public key is used to encrypt the plaintext and private is used to decrypt the ciphertext.

## Digital Signature

* Digital signatures are based on public key cryptography, also known as asymmetric cryptography. 

* Using a public key algorithm such as RSA, one can generate two keys that are mathematically linked: one private and one public. 

* To create a digital signature, signing software (such as an email program) creates a one-way hash of the electronic data to be signed. The private key is then used to encrypt the hash. The encrypted hash -- along with other information, such as the hashing algorithm -- is the digital signature. 

* The reason for encrypting the hash instead of the entire message or document is that a hash function can convert an arbitrary input into a fixed length value, which is usually much shorter. This saves time since hashing is much faster than signing.

## Digital signature verification

It is process of verification of signed data. It can be done using signer's public key.

