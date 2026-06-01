# Password Hashing, Weak Password Analysis &  Policy Fix (Kali Linux Lab)

## Overview
This project demonstrates how password hashing works and how weak passwords can be tested using wordlists in a controlled cybersecurity lab environment.

## Tools Used
- Kali Linux
- OpenSSL
- John the Ripper
- RockYou wordlist

## Concepts Covered
- Password hashing (SHA-512 crypt)
- Wordlist attacks
- Rules and mask-based cracking
- Password security fundamentals

## Steps Performed

1. Generated password hashes using OpenSSL
2. Stored hashes in hashes.txt
3. Attempted password cracking using John the Ripper with rockyou.txt
4. Wordlist attack alone was not sufficient
5. Used rule-based attack (--rules) to modify wordlist entries
6. Successfully cracked weak passwords
7. Saved cracked results to cracked.txt

##Results

- Initial wordlist attack using rockyou.txt did not fully crack all hashes
- Passwords were successfully cracked after enabling rule-based attack (--rules)
- Cracked passwords were saved to cracked.txt

### Key Outcome
- Rule-based modifications (e.g., adding numbers, capitalizing words) significantly improved cracking success

### Cracked Output
- Cracked passwords were saved to `cracked.txt`
- File contains recovered plaintext passwords from the hash file

### Example Result
- password123 → successfully cracked
- Password → successfully cracked
- Password123 → successfully cracked
### Output File
- All recovered passwords were stored in: cracked.txt

### Key Observation:
Simple passwords like "password123" are easily guessed, while complex passwords resist cracking attempts.


## Analysis of Results

- Wordlist attack alone was not sufficient to crack all passwords
- Enabling --rules allowed John the Ripper to generate variations of common passwords
- This included transformations such as:
  - password → Password
  - password → password123
  - football → Football1

### Conclusion:
Rule-based attacks are more effective than plain wordlists when passwords are slightly modified versions of common words.

## Policy Fix (Security Recommendations)

To improve password security:

- Enforce strong password policies (minimum length + complexity)
- Block common passwords (e.g. password123, 123456)
- Use salted hashing algorithms like bcrypt or Argon2 instead of simple SHA-512
- Implement multi-factor authentication (MFA)
- Regularly audit password strength in systems
- Enable account lockout after 5 failed attempts

## Example Command
```bash
openssl passwd -6 password123 > hashes.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
