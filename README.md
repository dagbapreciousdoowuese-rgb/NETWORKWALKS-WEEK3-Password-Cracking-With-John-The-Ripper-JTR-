# NETWORKWALKS-WEEK3-Password-Cracking-With-John-The-Ripper-JTR-
A password recovery lab using John the Ripper (JTR) and Johnny GUI to show PDF hash extraction and password security testing.



## Project Overview

This project was completed as part of the Networkwalks Week 3 Cybersecurity and Ethical Hacking practical training. It focused on using John the Ripper (JTR) and its graphical interface, Johnny, to recover the password of a password-protected PDF file. The project provided practical exposure to password recovery, hash extraction, and the importance of password security.


## Project Objectives

- Understand the basic concept of password cracking.
- Study John the Ripper as a password security testing tool.
- Install and configure Johnny GUI.
- Extract a password hash from a protected PDF file.
- Load the extracted hash into Johnny.
- Perform a password recovery attack.
- Verify the recovered password by opening the protected PDF.

## Tools and Technologies Used

- **John the Ripper (JTR):** Password security auditing and recovery tool.
- **Johnny GUI:** Graphical interface for operating John the Ripper.
- **Online Hash Extractor:** Used to extract the PDF hash.
- **Notepad:** Used to save the extracted hash as a text file.
- **Windows 11:** Operating system used for the practical exercise.

## Practical Implementation

### Downloading and Extracting John the Ripper

Downloaded the Windows version of John the Ripper and extracted the compressed ZIP file.

### Installing Johnny GUI

Downloaded and installed Johnny, the graphical interface for John the Ripper.

### Configuring Johnny

Opened Johnny's settings and configured the application by locating and selecting the `john.exe` executable from the JTR `run` folder.

### Extracting the PDF Hash

Uploaded the authorised training PDF to an online PDF hash extraction tool and generated its corresponding hash.

### Saving the Hash

Copied the extracted hash into Notepad and saved it as `hash1.txt`, ensuring that the hash retained the required `$pdf$` format.

### Loading the Hash into Johnny

Opened Johnny and imported the saved `hash1.txt` file using the Open Password File option.

### Performing the Password Recovery Attack

Selected Start New Attack in Johnny and allowed John the Ripper to process the hash and recover the password.

### Verifying the Recovered Password

Used the recovered password to open the protected PDF file successfully.

## Screenshots and Evidence

Screenshots documenting the practical implementation are available in the `Screenshots` folder.

Here are some important things They cover:

- John the Ripper download and extraction.
- Johnny installation and configuration.
- PDF hash extraction.
- Hash preparation and saving.
- Hash loading into Johnny.
- Password recovery process.
- Successful PDF access.


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/a310e0ea-e020-4c46-8966-d243cdfaa728" />

<img width="1387" height="1012" alt="image" src="https://github.com/user-attachments/assets/04b9ed53-beae-492f-bd1f-c524bcb256b0" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/573d9a18-8d6a-486b-a094-fe76d0146493" />

<img width="502" height="412" alt="image" src="https://github.com/user-attachments/assets/f00c7a01-a066-41f6-9e91-81b9b4e595a9" />

<img width="872" height="692" alt="image" src="https://github.com/user-attachments/assets/6e280ba7-ffc6-433c-a09e-3cd3c02ebcbe" />

<img width="767" height="1020" alt="image" src="https://github.com/user-attachments/assets/621df840-dc9c-456b-95dd-b22a03d59074" />

<img width="587" height="802" alt="image" src="https://github.com/user-attachments/assets/5074d253-a7ac-47a5-b50e-376bba15264a" />

<img width="1426" height="732" alt="image" src="https://github.com/user-attachments/assets/e83523fe-4d48-4cc7-888a-dffbbee77a5e" />


## Key Learning Outcomes

Through this project, I gained practical experience with:

- Using John the Ripper for password security testing.
- Understanding the relationship between protected files and password hashes.
- Extracting and preparing hashes for password recovery.
- Using a graphical interface to operate a cybersecurity tool.
- Understanding how weak or common passwords can be vulnerable to password recovery attacks.
- Verifying password recovery results.

I also learnt the importance of using strong and unique passwords to protect sensitive files.

## Conclusion

This project provided practical exposure to password recovery using John the Ripper and Johnny GUI.

It helped me understand the basic workflow involved in extracting a password hash, loading it into a password recovery tool, and verifying the recovered password.

**Training:** Networkwalks Cybersecurity & Ethical Hacking  
**Project:** Week 3 – Project Module 1  
**Focus:** Password Cracking with John the Ripper

---

*This project was conducted strictly for educational purposes using the authorised training file provided for the project.*
