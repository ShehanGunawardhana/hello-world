# Software Engineering — Lab 05 (Maven Session)

## Student Information
* **Module Title:** Software Engineering
* **Full Name:** Malintha Shehan
* **Student Registration Number:** [245032E]
* **Group:** [Batch 24]

---

## Task Summary

### Part 01: Maven Console Application with JColor
* **Purpose:** To learn basic Apache Maven project structure, manage external dependencies using `pom.xml`, and package an application into an executable JAR.
* **Implementation:**
  * Created a Maven project (`com.mycompany.app:hello-world`) using the `maven-archetype-quickstart` template.
  * Added the `com.diogonunes:JColor` dependency (v5.5.1) to colorize console output using ANSI escape sequences.
  * Configured the `maven-shade-plugin` (v3.6.0) to package all dependencies into a single runnable "Fat JAR".
  * Updated `App.java` to output colored text ("Green text", "Red on white") and standard text ("Hello World!").

---

## Build and Run Instructions

### Prerequisites
* Java Development Kit (JDK 17 or higher)
* Apache Maven

### 1. Build the Application
Open a terminal in the root folder of the project and run:
```bash
mvn clean package