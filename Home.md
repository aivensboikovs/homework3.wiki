# Description:
The ElGamal encryption algorithm is a public-key encryption scheme that provides both confidentiality and authentication. It was developed by Taher Elgamal in 1985 and is based on the Diffie-Hellman key exchange protocol.

Here's a brief overview of how the ElGamal encryption algorithm works:

## Key Generation:
Choose a large prime number, p, and a primitive root modulo p, g.
Select a random private key, x, such that 1 < x < p-1.
Compute the public key, y, as y = g^x mod p.

## Encryption:
Convert the message (plaintext) into a numerical representation, for example, by using ASCII values.
Choose a random number, k, such that 1 < k < p-1.
Compute the first ciphertext component, c1, as c1 = g^k mod p.
Compute the second ciphertext component, c2, as c2 = (message * y^k) mod p.

## Decryption:
Given the ciphertext components, c1 and c2, the recipient can use their private key, x, to compute the shared secret key, s, as s = c1^x mod p.
Recover the original message by computing message = (c2 * s^(-1)) mod p, where s^(-1) is the modular inverse of s modulo p.
The security of ElGamal encryption relies on the difficulty of the discrete logarithm problem, which involves finding the exponent x given g, y, and p. The encryption algorithm provides semantic security, meaning that the ciphertext does not reveal any information about the plaintext without knowledge of the private key.

# Usage

### Generate random prime number
![image](https://github.com/aivensboikovs/homework3/assets/134859517/3f5e855d-b78f-4420-a24d-35715f088750)
### Generate public and private keys
![image](https://github.com/aivensboikovs/homework3/assets/134859517/653a4cdd-c589-4986-b838-a8bb38a56047)
### Encrypt a message
![image](https://github.com/aivensboikovs/homework3/assets/134859517/0e51d694-fe04-4193-aa96-a18b82cd69bd)
### Decrypt a message
![image](https://github.com/aivensboikovs/homework3/assets/134859517/47011119-161c-49a5-9061-9b5073283927)
### Example usage
![image](https://github.com/aivensboikovs/homework3/assets/134859517/6fc8e2c7-a80c-44e5-ae00-fda4f4ac850c)



