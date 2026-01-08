## 🔓 Broken Access Control – URL-Based Restriction Bypass

### **Vulnerability Type**
- Broken Access Control
<img width="981" height="404" alt="237383503-2831b77f-66b6-4d2b-a3cd-d1b8b6676942" src="https://github.com/user-attachments/assets/f8ad1a77-560d-4f28-a4b0-efa8c53d1b3c" />

---

### **Description**
- The `/admin` endpoint is restricted only at the front-end level
- The back-end application trusts the `X-Original-URL` HTTP header
- This allows an attacker to bypass access controls without authentication

---

### **How It Was Identified**
- Direct access to `/admin` was blocked
- A normal request was intercepted using Burp Suite
- The `X-Original-URL: /admin` header was added to the request
- The server returned the admin panel
<img width="727" height="264" alt="237387563-d6476bc9-ad92-4194-aef8-5a024a3a6ac1" src="https://github.com/user-attachments/assets/72ff8d7a-3423-45e7-b38e-b77e8d115344" />
<img width="727" height="264" alt="237387563-d6476bc9-ad92-4194-aef8-5a024a3a6ac1" src="https://github.com/user-attachments/assets/51f95473-f5e2-4245-b844-c454a1b3418f" />

---

### **Impact**
- Unauthenticated access to admin functionality
- Ability to perform privileged actions
- User `carlos` was successfully deleted
- In real-world applications, this could lead to full system compromise

---
<img width="1221" height="368" alt="237387054-cc922759-d1c6-40f0-9c38-5b33147d40a2" src="https://github.com/user-attachments/assets/aa57f663-649c-40e7-9a3c-fed691bac399" />

### **Proof of Concept**

GET / HTTP/1.1
Host: target.com
X-Original-URL: /admin
# Broken-Access-Control-
Practicing portswigger labs of web security (Broken Access Control) 

### **Root Cause**
- Access control enforced only on the front end
- Back-end does not validate authorization
- Client-controlled headers are trusted

---

### **Recommended Fix**
- Enforce authorization checks on the server side
- Do not trust headers like `X-Original-URL`
- Restrict internal routing headers from external requests
- Implement centralized role-based access control
<img width="1185" height="216" alt="237394497-c75449e0-ae59-474b-953a-64196706b59f" src="https://github.com/user-attachments/assets/f9f19fe1-4b0b-4fa2-84d7-b79c5eea78c6" />
