# CS 305 – Software Security

## Artemis Financial Project Reflection

**1. Briefly summarize your client, Artemis Financial, and its software requirements.**

Artemis Financial is a financial consulting company that helps clients develop personalized financial plans. The company wanted to improve the security of its software application to protect sensitive financial information. My responsibility was to identify security vulnerabilities and implement appropriate security measures to protect data and improve communication security.

**2. What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely?**

I did well identifying potential vulnerabilities through manual code reviews and dependency checks. I also researched appropriate mitigation techniques instead of simply ignoring vulnerabilities. Coding securely is important because it helps prevent unauthorized access, data breaches, and financial losses. Software security adds value to a company by protecting sensitive information, maintaining customer trust, and reducing security risks.

**3. Which part of the vulnerability assessment was challenging or helpful to you?**

The most challenging part of the vulnerability assessment was understanding the results of the OWASP Dependency-Check reports and determining which vulnerabilities actually affected the application. Learning how to identify false positives and research reported vulnerabilities was helpful because it improved my understanding of software security.

**4. How did you increase layers of security?**

I increased the layers of security by implementing SHA-256 hashing for checksum verification, configuring HTTPS, and generating a certificate to support encrypted communication. In the future, I would continue using OWASP Dependency-Check, the National Vulnerability Database (NVD), and manual code reviews to identify vulnerabilities and determine appropriate mitigation techniques.

**5. How did you make certain the code and software application were functional and secure?**

I used functional testing and static testing to evaluate the application. After refactoring the code, I checked the application's functionality and HTTPS configuration. Running another dependency check and reviewing the updated code helped determine whether the changes introduced additional security vulnerabilities.

**6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

Throughout this course, I used Eclipse, Maven, OWASP Dependency-Check, the National Vulnerability Database, Java Keytool, and Java's built-in cryptographic libraries. I also learned the importance of regularly updating dependencies, reviewing code for vulnerabilities, protecting passwords, and using secure communication protocols. These tools and practices will be helpful in future software development and cybersecurity projects.

**7. What might you show future employers from this assignment?**

I would show future employers my completed Artemis Financial Practices for Secure Software Report. This project demonstrates my ability to identify security vulnerabilities, research mitigation techniques, refactor existing code, and implement security measures. It also shows my understanding of secure coding practices and my ability to apply them to a realistic business scenario.
