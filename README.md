# CS-305: Software Security

Through the analysis of advanced security concepts, I’ve learned how to develop secure code that complies with security testing protocols. In addition to exploring and implementing security concepts through code, I’ve also learned why and how to apply encryption technologies and techniques to communicate securely.

---

## Repository Contents
* `README.md` - Project scenario and reflections
* `CS 305 Project Two.pdf` - Practices for Secure Software Report

---

## Project Scenario

You work as a developer for a software engineering company called Global Rain. Global Rain specializes in custom software design and development. The software is for entrepreneurs, businesses, and government agencies around the world. Part of the company’s mission is “Security is everyone’s responsibility.” Global Rain has promoted you to its new agile scrum team.

At Global Rain, you work with a client, Artemis Financial. Artemis Financial is a consulting company that develops individualized financial plans for its customers. The financial plans include savings, retirement, investments, and insurance.

Artemis Financial wants to modernize its operations. As a crucial part of the success of its custom software, the company also wants to use the most current and effective software security. Artemis Financial has a public web interface. The company is seeking Global Rain’s expertise on how to protect its client data and financial information.

Specifically, Artemis Financial wants to add a file verification step to its web application to ensure secure communications. When the web application is used to transfer data, the company will need a data verification step in the form of a checksum. You must take Artemis Financial’s existing software application and add secure communication mechanisms to meet the company’s software security requirements. You’ll deliver a production- quality integrated application that includes secure coding protocols.

---

## Week 8 Journal: Essential Questions

> **Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**

Artemis Financial, a client of my employer Global Rain, is a consulting company that develops financial plans for its customers, including savings, retirement, investments, and insurance. Artemis Financial sought expertise to secure its RESTful web API, which involved identifying security vulnerabilities and implementing checksum verification and Transport Layer Security.

> **What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?**

When I found my client’s software security vulnerabilities, I broke things down into manageable pieces and next steps. I started by documenting my findings, then researching the vulnerabilities and possible solutions before taking any action to remediate them. It’s important to code securely because certain vulnerabilities could allow malicious actors to manipulate or steal sensitive data, identities, and assets. When it comes to a company’s overall well-being, secure software promotes customer trust while avoiding costly losses or remediation efforts.

> **Which part of the vulnerability assessment was challenging or helpful to you?**

The vulnerability assessment provided helpful information that is difficult to gather from one method alone. Functional testing and manual code review is useful but limited in its dependency on the developer’s expectations and knowledge. Utilizing a process flow diagram and an automated vulnerability scanner can help to ensure major security areas and gaps are covered.

> **How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased layers of security by following a defense-in-depth approach so that an application does not rely on a single barrier. This involved encrypting data at rest and in transit, using certificates for authentication, and verifying the integrity of data with cryptographic hashes. In the future, I would continue to leverage open-source tools to conduct vulnerability scans at the application level. I would also implement monitoring tools to detect and prevent vulnerabilities at the network and endpoint levels, among others, to increase layers of defense.

> **How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I made certain the code and software application were functional and secure by running the program to ensure the application behaves as expected, and conducting vulnerability scans after each iteration to ensure refactored code does not introduce any new vulnerabilities.

> **What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

The OWASP Foundation was an essential resource that provided free information, tools, and standards to write secure code. It was also helpful to follow the Vulnerability Assessment Process Flow Diagram provided by SNHU, and the secure coding practices from Iron-Clad Java: Building Secure Web Applications.

> **Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

The second project from this course demonstrates my understanding of modern encryption methods and ability to implement secure coding practices. Alongside the code is writing that shows my thought process, documentation, and understanding of the importance of software security for the sake of the product, stakeholders, and community at large.
