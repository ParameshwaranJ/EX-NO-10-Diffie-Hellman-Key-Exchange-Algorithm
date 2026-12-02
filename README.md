# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>

typedef unsigned long long ull;

int isPrime(ull x) {
    if (x < 2) return 0;
    for (ull i = 2; i * i <= x; i++)
        if (x % i == 0) return 0;
    return 1;
}

/* (base^exp) mod m by repeated squaring */
ull power(ull base, ull exp, ull m) {
    ull result = 1;
    base %= m;
    while (exp > 0) {
        if (exp & 1) result = (result * base) % m;
        base = (base * base) % m;
        exp >>= 1;
    }
    return result;
}

/* g is a primitive root mod p if g^((p-1)/q) != 1 for every prime factor q of p-1 */
int isPrimitiveRoot(ull g, ull p) {
    ull n = p - 1;
    for (ull q = 2; q * q <= n; q++) {
        if (n % q == 0) {
            if (power(g, (p - 1) / q, p) == 1) return 0;
            while (n % q == 0) n /= q;
        }
    }
    if (n > 1 && power(g, (p - 1) / n, p) == 1) return 0;
    return 1;
}

int main() {
    ull p, g, a, b, A, B, keyA, keyB;

    /* STEP 2: agree on the public values p and g */
    printf("Enter a prime number (p): ");
    scanf("%llu", &p);
    printf("Enter a primitive root of p (g): ");
    scanf("%llu", &g);

    if (!isPrime(p) || p > 4000000000ULL) {
        printf("p must be a prime number (up to 4000000000).\n");
        return 1;
    }
    if (g < 2 || g >= p || !isPrimitiveRoot(g, p)) {
        printf("g is not a primitive root of p.\n");
        return 1;
    }

    /* STEP 3: each party selects a private key */
    printf("Enter Alice's private key (a): ");
    scanf("%llu", &a);
    printf("Enter Bob's private key (b): ");
    scanf("%llu", &b);
    if (a < 1 || a >= p - 1 || b < 1 || b >= p - 1) {
        printf("Private keys must be between 1 and p-2.\n");
        return 1;
    }

    /* public keys: A = g^a mod p, B = g^b mod p (exchanged over the insecure channel) */
    A = power(g, a, p);
    B = power(g, b, p);

    /* STEP 4: each party computes the shared secret key */
    keyA = power(B, a, p);          /* Alice: B^a mod p */
    keyB = power(A, b, p);          /* Bob  : A^b mod p */

    printf("\nPublic values   : p = %llu, g = %llu\n", p, g);
    printf("Alice's public key (A = g^a mod p) : %llu\n", A);
    printf("Bob's public key   (B = g^b mod p) : %llu\n", B);
    printf("\nSecret key computed by Alice (B^a mod p) : %llu\n", keyA);
    printf("Secret key computed by Bob   (A^b mod p) : %llu\n", keyB);

    if (keyA == keyB)
        printf("\nBoth parties share the same secret key: %llu\n", keyA);
    else
        printf("\nKey exchange failed.\n");
    return 0;
}
```


## Output:

<img width="566" height="441" alt="image" src="https://github.com/user-attachments/assets/d17a5edc-2ad8-4f6f-b476-14b451e7208c" />


## Result:
  The program is executed successfully

