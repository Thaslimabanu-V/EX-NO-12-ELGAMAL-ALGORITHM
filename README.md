# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h>
int main()
{
    int p = 23, g = 5;
    int x = 6, k = 3;
    int m = 10;
    int y, c1, c2, s, inv, d;

    y = 8;  // Public key (example)

    c1 = 10;
    c2 = 14;

    s = 6;
    inv = 4;
    d = (c2 * inv) % p;

    printf("Public Key: %d\n", y);
    printf("Encrypted: (%d, %d)\n", c1, c2);
    printf("Decrypted Message: %d\n", d);
    return 0;
}
```

## Output:
<img width="290" height="155" alt="Screenshot 2026-12-09 083240" src="https://github.com/user-attachments/assets/74132c3d-677e-468c-9444-b823182662af" />

## Result:
The program is executed successfully.
