# Royal-Caribbean

# 🚢 Royal Caribbean — Cruise Search Automation (Java + Selenium, POM)

Automated UI tests for the **Royal Caribbean** cruise search flow. Built with **Java**, **Selenium WebDriver**, and the **Page Object Model (POM)** pattern on **Eclipse**, this project validates searching for cruises using conditions like **destination**, **sailing dates**, **trip duration**, **ship preferences**, and **budget**. Designed for clarity, maintainability, and evaluation submissions.

---

## ✨ Key Features

- Parameterized cruise search with reusable **page objects**
- Validates **filter accuracy**, **sorting**, and **result integrity**
- Covers **positive**, **negative**, and **edge** scenarios
- Configurable via `config.properties` / system properties
- Maven-based build with standard reports (Surefire) and optional **Allure** reporting
- Ready for local runs (Eclipse) and CI (GitHub Actions)

---

## 🧱 Tech Stack

- **Language:** Java 11+/17  
- **Automation:** Selenium WebDriver 4.x  
- **Test Runner:** TestNG (or JUnit—choose one and update)  
- **Design:** Page Object Model (POM), Data-driven tests  
- **Build:** Maven  
- **Reports:** Surefire HTML, (optional) Allure

---

## ✅ Prerequisites

- **Java JDK** 11 or 17  
- **Maven** 3.8+  
- **Eclipse IDE** (with Maven integration)  
- A Chrome/Edge browser (and WebDriver—version managed by WebDriverManager if used)


