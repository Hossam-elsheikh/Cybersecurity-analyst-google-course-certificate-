Minimizing Vulnerabilities

- **Minimize Attack Surface Area:** Reduce potential points of exploitation by disabling unnecessary software features, restricting access, and enforcing strong password policies.
- **Principle of Least Privilege:** Grant users only the minimum access necessary for their tasks to limit potential damage from a security breach.

Layered Security and Responsibility

- **Defense in Depth:** Implement multiple security controls, such as multi-factor authentication, firewalls, and intrusion detection systems, to create layers of defense.
- **Separation of Duties:** Distribute privileges to prevent any single individual from misusing the system or engaging in fraudulent activities.

Practical Security Management

- **Keep Security Simple:** Avoid overly complex security solutions that can become unmanageable and hinder collaboration.
- **Fix Security Issues Correctly:** Promptly identify the root cause of security incidents, correct vulnerabilities, and conduct testing to ensure successful repairs.
## Additional OWASP security principles

### **Establish secure defaults**

This principle means that the optimal security state of an application is also its default state for users; it should take extra work to make the application insecure. 

### **Fail securely**

Fail securely means that when a control fails or stops, it should do so by defaulting to its most secure option. For example, when a firewall fails it should simply close all connections and block all new ones, rather than start accepting everything.

### **Don’t trust services**

Many organizations work with third-party partners. These outside partners often have different security policies than the organization does. And the organization shouldn’t explicitly trust that their partners’ systems are secure. For example, if a third-party vendor tracks reward points for airline customers, the airline should ensure that the balance is accurate before sharing that information with their customers.

### **Avoid security by obscurity**

The security of key systems should not rely on keeping details hidden. Consider the following example from OWASP (2016): [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/2016-risks/)

The security of an application should not rely on keeping the source code secret. Its security should rely upon many other factors, including reasonable password policies, defense in depth, business transaction limits, solid network architecture, and fraud and audit controls.