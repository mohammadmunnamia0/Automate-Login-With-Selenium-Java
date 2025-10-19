# 🧪 Selenium Automation Tests (Java)

This project contains **end-to-end automated test cases** for login functionality using **Selenium WebDriver** with **Java**.  
It tests both **positive** and **negative** login scenarios on [Practice Test Automation](https://practicetestautomation.com/practice-test-login/).

---

## 🚀 Project Overview

This project demonstrates how to use **Selenium WebDriver** for browser automation in Java.  
It includes 3 test cases to validate login behavior under different conditions.

---

## 🧩 Test Cases

### ✅ **Test Case 1: Positive Login Test**
**Goal:** Verify successful login with valid credentials.

**Steps:**
1. Open the login page.  
2. Type username: `student`  
3. Type password: `Password123`  
4. Click **Submit** button.  
5. Verify:
   - Page URL contains  
     `practicetestautomation.com/logged-in-successfully/`
   - Page text contains  
     `"Congratulations"` or `"successfully logged in"`.
   - The **Log out** button is displayed.

---

### ❌ **Test Case 2: Negative Username Test**
**Goal:** Verify system response when username is invalid.

**Steps:**
1. Open the login page.  
2. Type username: `incorrectUser`  
3. Type password: `Password123`  
4. Click **Submit** button.  
5. Verify:
   - Error message is displayed.
   - Error message text is `"Your username is invalid!"`.

---

### ❌ **Test Case 3: Negative Password Test**
**Goal:** Verify system response when password is invalid.

**Steps:**
1. Open the login page.  
2. Type username: `student`  
3. Type password: `incorrectPassword`  
4. Click **Submit** button.  
5. Verify:
   - Error message is displayed.
   - Error message text is `"Your password is invalid!"`.

---

## ⚙️ Tech Stack

| Tool / Library | Description |
|----------------|--------------|
| **Java (JDK 8+)** | Programming language |
| **Selenium WebDriver** | Web browser automation |
| **ChromeDriver** | Used to run Chrome browser tests |
| **JUnit / TestNG** *(optional)* | For test execution & assertions |
| **Eclipse IDE** | Development environment |

---
