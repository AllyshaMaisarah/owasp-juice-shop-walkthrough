# Lab 4: Active Activity - OWASP Juice Shop 

* **Name:** Allysha Maisarah Binti Zakaria
* **ID:** 52215226181
* **Group / Class:** L01-B01
* **Target Application:** OWASP Juice Shop (`http://localhost:3000`)

---

## Executive Summary

This report highlights the details of security testing done on **OWASP Juice Shop** that is being hosted on a local machine. Four web application vulnerabilities have been successfully exploited in this exercise using various techniques such as DOM-based XSS attack, weak default credentials, SQLi Authentication bypass, and targeted account takeover through information disclosure & SQLi.

| Finding # | Vulnerability Name | Target Vector | Impact |
| :--- | :--- | :--- | :--- |
| **1** | DOM Cross-Site Scripting (DOM XSS) | Search Bar (`/#/search?q=`) | Arbitrary JavaScript execution in victim's browser |
| **2** | Weak Password / Default Credentials | Login Form (`admin@juice-sh.op`) | Full administrative account compromise |
| **3** | SQL Injection Authentication Bypass | Login Form (`' OR true --`) | Authentication bypass to Administrator account |
| **4** | Broken Authentication & Info Disclosure | About Us Page & Login Form | Targeted takeover of user `bender@juice-sh.op` |
| **5** | Password Strength (Broken Authentication) | Login API (`/rest/user/login`) | Administrator password recovered (`admin123`) via brute force |

---

## Detailed Findings & Exploitation Steps

### Finding 1: DOM Cross-Site Scripting (DOM XSS)

* **Description:** DOM-based Cross-Site Scripting occurs when an application contains client-side JavaScript that processes data from an untrusted source (in this case, the URL search parameter) in an unsafe way, usually by writing the data directly back to the Document Object Model (DOM). .
* **Vulnerability Details:** The search query parameter `q` is reflected directly into the page's search results header without proper input sanitization or context-aware encoding, allowing raw HTML and script tags to execute.

#### Steps to Reproduce:
1. Navigate to the application (`http://localhost:3000`) and input a test string (e.g., `bye`) into the search bar to observe how the query reflects in the URL:
   ```text
   http://localhost:3000/#/search?q=bye
   ```
   ![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture1.jpg)
2. Craft an XSS payload using an `<iframe>` element with a `javascript:` URI:
   ```html
   <iframe src="javascript:alert(`xss`)">
   ```
   ![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture2.jpg)
3. URL-encode the payload and append it to the search parameter in the browser's address bar:
   ```text
   http://localhost:3000/#/search?q=%3Ciframe%20src%3D%22javascript:alert(%60xss%60)%22%3E
   ```
4. **Result:** The browser renders the iframe, triggers a JavaScript alert popup displaying `xss`, and completes the DOM XSS challenge.
   ![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture3.jpg)

---

### Finding 2: Weak Password 

* **Description:** Administrative or default accounts configured with weak, easily guessable dictionary passwords expose applications to trivial unauthorized access.
* **Vulnerability Details:** The primary administrator account (`admin@juice-sh.op`) uses the weak password `admin123`.
![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture4.jpg)

#### Steps to Reproduce:
1. Navigate to the Login page (`http://localhost:3000/#/login`).
2. Enter the administrator email address: `admin@juice-sh.op`
3. Enter the weak password: `admin123`
4. Click **Log in**.
5. **Result:** Successful authentication as `admin@juice-sh.op`, granting full administrative privileges.

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture5.jpg)

---

### Finding 3: Admin Section (SQL Injection Authentication Bypass)

* **Description:** SQL Injection (SQLi) occurs when user-supplied input is concatenated directly into database queries without parameterization, allowing an attacker to alter the query's boolean logic.
* **Vulnerability Details:** The login form's email field is vulnerable to SQL injection. Injecting `' OR true --` forces the backend query to evaluate as `TRUE` and comments out the password check, logging in as the first user in the database table (the administrator).

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture6.jpg)

#### Steps to Reproduce:
1. Navigate to the Login page (`http://localhost:3000/#/login`).
2. In the **Email** field, enter the SQL injection payload:
   ```sql
   ' OR true --
   ```
3. Enter any arbitrary character (e.g., `;`) in the **Password** field.
4. Click **Log in**.
5. **Result:** Authentication is bypassed, logging directly into the `admin@juice-sh.op` account.

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture7.jpg)

---

### Finding 4: Account Takeover (`bender@juice-sh.op`)

* **Description:** Exposing sensitive user identifiers in public-facing sections combined with SQL injection enables targeted account takeovers.
* **Vulnerability Details:** The customer feedback carousel on the **About Us** page leaks a partially masked email (`***der@juice-sh.op`), identifying the user `bender@juice-sh.op`. Using a SQL comment injection (`'--`) bypasses password verification specifically for Bender's account.

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture8.jpg)

#### Steps to Reproduce:
1. Inspect the **About Us** page (`/#/about`) under **Customer Feedback** to identify the user handle `***der@juice-sh.op` (`bender@juice-sh.op`).

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture9.jpg)

3. Navigate to the Login page (`http://localhost:3000/#/login`).
4. Enter Bender's email followed by a single quote and SQL comment in the **Email** field:
   ```sql
   bender@juice-sh.op'--
   ```
5. Enter any dummy password (e.g., `xbskk`) and click **Log in**.
6. **Result:** The Account dropdown confirms successful authentication as `bender@juice-sh.op`.

![image alt](https://github.com/sharah02/owasp-juice-shop-walkthrough/blob/b4cde06f16be56f9eb8a32c8a9133b744ae79e9d/Picture10.jpg)

### Finding 5: Password Strength (Broken Authentication)

- **Description:** The admin's email address, `admin@juice-sh.op`, is publicly visible as the author of a product review in the shop, and the login endpoint lacks brute-force protection or rate limiting.
- **Vulnerability Details:** By intercepting the `POST /rest/user/login` request with Burp Suite and running a Sniper Intruder attack with a common-passwords wordlist, the weak administrator password (`admin123`) can be recovered without SQL injection.

#### Steps to Reproduce:
1. With Burp Proxy intercepting, submit the login form using the admin email (`admin@juice-sh.op`) and a dummy password (`Test`).
![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture11.png)
2. Burp captures the `POST /rest/user/login` request, and the server responds with `401 Unauthorized` and the message `"Invalid email or password."`
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture12.png)
3. Forward the captured request to **Intruder** (`Ctrl+I`) in order to start a brute-forcing attempt.
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture13.png)
4. Configure a **Sniper** attack on the password field by placing one marker (`§`) around the password value (`{"email":"admin@juice-sh.op","password":"§Test§"}`).
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture14.png)
5. Under **Payloads**, choose **Simple list** and load a common-passwords wordlist found on GitHub.
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture15.png)
6. Start the attack and sort the results by **Status code** and **Length**. Every incorrect password returns `401` with a short response (`417`), while one payload (`admin123`) returns `200 OK` with a noticeably longer response (`1174`) containing an authentication token (JWT).
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture16.png)
7. Log in through the browser using `admin@juice-sh.op` / `admin123`. Juice Shop shows the `"challenge solved"` notification.
   ![image alt](https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough/blob/683eb46ed27e022133a7ba88829cb667adf53de2/Picture17.png)
8. **Result:** The administrator password is recovered as `admin123`, giving full control of the admin account.
---

## Limitations & Analysis

- **Scope:** Testing was strictly confined to a locally hosted OWASP Juice Shop training environment, no external or production infrastructure was targeted.
- **Testing Methodology:** Findings 1 through 4 were conducted manually via browser UI interaction, while Finding 5 utilized Burp Suite Proxy and Intruder to perform a dictionary-based credential brute-force attack.
- **Intentionally Vulnerable Target:** OWASP Juice Shop is designed with deliberate security flaws for educational practice.
- **Root Cause Commonality:** Findings 2 through 5 stem from insufficient input validation/sanitization, lack of rate limiting, and weak authentication controls. In a production environment, DOM XSS can lead to session hijacking, while SQL injection, weak credentials, and unthrottled login endpoints result in complete administrative compromise.

---

## Security Recommendations

1. **Context-Aware Output Encoding:** Sanitize and encode all user-supplied input before rendering it in the DOM to mitigate XSS attacks.
2. **Parameterized Queries (Prepared Statements):** Never concatenate raw user input into SQL statements. use parameterized queries to eliminate SQL injection.
3. **Strong Password Policies & MFA:** Enforce password complexity requirements, disallow default credentials, and implement account lockout or rate-limiting mechanisms.
4. **Minimize Information Disclosure:** Mask or omit internal user email addresses and sensitive hints from public-facing pages such as customer reviews.
