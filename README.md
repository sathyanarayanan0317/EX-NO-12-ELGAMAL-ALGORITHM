# EX-NO-12-ELGAMAL-ALGORITHM

### DEVELOPER: Sathyanarayanan M
### REGISTER NO: 212224040300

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

long long int power(long long int base, long long int exp, long long int mod) {
    long long int result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1) {
            result = (result * base) % mod;
        }
        exp = exp >> 1;
        base = (base * base) % mod;
    }
    return result;
}

long long int modInverse(long long int a, long long int m) {
    a = a % m;
    for (long long int x = 1; x < m; x++) {
        if ((a * x) % m == 1) {
            return x;
        }
    }
    return 1;
}

int main() {
    long long int p, g, x, y, k, m, c1, c2, s, s_inv, decrypted_m;

    printf("DEVELOPER: ADITHYA NM\n");

    printf("Enter a prime number (p): ");
    scanf("%lld", &p);

    printf("Enter a primitive root of p (g): ");
    scanf("%lld", &g);

    printf("Enter receiver's private key (x): ");
    scanf("%lld", &x);

    y = power(g, x, p);

    printf("\n--- Key Generation ---\n");
    printf("Public Key (p, g, y) : (%lld, %lld, %lld)\n", p, g, y);
    printf("Private Key (x)      : %lld\n", x);

    printf("\nEnter plaintext message (m < p): ");
    scanf("%lld", &m);

    printf("Enter random integer (k): ");
    scanf("%lld", &k);

    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    printf("\n--- Encryption ---\n");
    printf("Ciphertext (c1, c2)  : (%lld, %lld)\n", c1, c2);

    s = power(c1, x, p);
    s_inv = modInverse(s, p);
    decrypted_m = (c2 * s_inv) % p;

    printf("\n--- Decryption ---\n");
    printf("Shared secret (s)    : %lld\n", s);
    printf("Modular inverse      : %lld\n", s_inv);
    printf("Decrypted message (m): %lld\n", decrypted_m);

    if (m == decrypted_m) {
        printf("\nElGamal Encryption & Decryption Successful!\n");
    } else {
        printf("\nDecryption Failed!\n");
    }

    return 0;
}
```


## Output:
<img width="1917" height="910" alt="image" src="https://github.com/user-attachments/assets/3fd86566-57db-4f27-bbfa-df3f9ac9a2a5" />



## Result:
The program is executed successfully.
