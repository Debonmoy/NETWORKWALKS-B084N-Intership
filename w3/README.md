# Week 3: Password Auditing and Password Cracking

**Author:** Debonmoy Pal

## Overview

As part of Week 3 of my Cybersecurity Internship at Network Walks, I explored password auditing and dictionary-based password-cracking techniques.

The objective of this practical task was to understand how password-protected PDF documents can be assessed, how password hashes are used during the recovery process, and how tools such as **John the Ripper** and **Johnny GUI** can help test password strength.

I also used Network Walks' browser-based **Hash Calculator & Password Cracker** to perform a dictionary-based password recovery exercise.

## Tools Used

- **John the Ripper** – Password-cracking tool used to test candidate passwords against a hash.
- **Johnny GUI** – Graphical interface for configuring and managing John the Ripper sessions.
- **Network Walks Hash Calculator & Password Cracker** – Browser-based tool used for hash analysis and password recovery.
- **PDF document** – Password-protected file used for the practical exercise.

## Practical Implementation

### 1. Extracting the PDF Hash

I started with a password-protected PDF document. Before attempting password recovery with John the Ripper, I needed the hash associated with the PDF.

Using the PDF hash extraction workflow, I obtained the hash in the `$pdf$` format. This hash could then be supplied to a password-auditing tool for testing.

The hash represents the password-protected document's verification data; it is not the original password itself.

### 2. Configuring John the Ripper with Johnny GUI

Next, I opened Johnny, the graphical interface for John the Ripper.

I configured Johnny by:

1. Opening the **Settings** section.
2. Selecting the location of the installed John the Ripper executable.
3. Checking that Johnny detected the installed version correctly.
4. Preparing the extracted PDF hash for the cracking session.

This allowed me to manage the password-auditing process through a graphical interface rather than relying entirely on terminal commands.

### 3. Running the Password-Cracking Session

After configuring the environment, I started a password-cracking session against the extracted PDF hash.

I used a dictionary-based approach, where candidate passwords were tested against the hash. Johnny displayed the session progress and the result of the attempt.

The session completed successfully, and Johnny reported that the password had been recovered.

### 4. Using Network Walks' Online Password Cracker

I also performed the exercise using Network Walks' browser-based Hash Calculator & Password Cracker.

The process involved:

1. Opening the Hash Calculator & Password Cracker.
2. Providing the extracted PDF hash in the appropriate input area.
3. Running the dictionary-based password recovery process.
4. Monitoring the candidate passwords being tested.
5. Checking the result displayed after a successful match.

The tool eventually displayed a successful password recovery message.

**Recovered PDF password:** `password1`

### 5. Verifying the Recovered Password

After recovering the password, I used it to unlock the protected PDF document and verify that the recovery result was correct.

This completed the practical exercise and demonstrated how a weak password can be identified through dictionary-based password testing.

## Results

| Task | Result |
|---|---|
| PDF hash extraction | Successful |
| Hash format identified | `$pdf$` |
| Johnny configuration | Successful |
| John the Ripper session | Completed |
| Browser-based password recovery | Successful |
| Recovered password | `password1` |
| PDF password verification | Successful |

## Key Learnings

This practical session helped me understand several important concepts:

- **Password hashes:** Password-protected files use hash-based verification mechanisms that can be tested during an authorized password audit.
- **Dictionary attacks:** Common passwords and predictable combinations may be discovered by testing entries from a wordlist.
- **John the Ripper:** I learned how to use a widely used password-auditing tool to test password hashes.
- **Johnny GUI:** I explored how a graphical interface can simplify the configuration and monitoring of password-cracking sessions.
- **Password strength:** Weak and commonly used passwords can be vulnerable to dictionary-based attacks, highlighting the importance of longer, unique, and unpredictable passwords.

## Conclusion

Completing this task gave me practical exposure to password auditing and PDF password recovery using both John the Ripper with Johnny GUI and Network Walks' online password-cracking tool.

The most important takeaway was that password security should not rely on secrecy alone. Using strong, unique passwords and avoiding common dictionary words can significantly improve resistance to password-cracking attempts.

This was a valuable hands-on learning experience during my cybersecurity internship, helping me better understand how password weaknesses can be identified and why strong authentication practices matter.

---

**Note:** All password-auditing and recovery activities described here were performed as part of the authorized internship lab exercise.
