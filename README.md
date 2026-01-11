# 🚀 Qacart Performance Testing

Welcome to the **Qacart Performance Testing** project! This repository contains a comprehensive **Apache JMeter** test plan designed to stress-test and validate the performance of the Qacart Todo application (`todo.qacart.com`).

ensure your application can handle the load like a champ! 💪

## 📂 Project Overview

This performance test simulates a real-world user journey, covering critical potential bottlenecks. From signing up to managing daily tasks, we've got it covered.

### 🎭 Scenarios Covered
The test execution flows through the following user actions:

1.  **🌐 Visit Signup Page**:
    -   Simulates a user navigating to the signup page (`/signup`).
    -   *Checks*: Verifies the page loads successfully (HTTP 200).

2.  **📝 User Registration (API)**:
    -   **Endpoint**: `POST api/v1/users/register`
    -   **Logic**: Dynamically generates a unique email (e.g., `test12345@gmail.com`) using a random number generator to ensure every test run is unique.
    -   **Extraction**: Captures the `access_token` automatically for subsequent authenticated requests.
    -   *Checks*: HTTP 201 Created & verifies `access_token` is present in the response.

3.  **📂 Retrieve Tasks**:
    -   **Endpoint**: `GET /api/v1/tasks`
    -   **Authentication**: Uses the extracted Bearer Token.
    -   *Checks*: HTTP 200 OK.

4.  **✅ Add New Task**:
    -   **Endpoint**: `POST /api/v1/tasks`
    -   **Action**: Adds a persistent "Test" item to the user's todo list.
    -   *Checks*: HTTP 201 Created & validates the response body contains the item name.

---

## ⚙️ Load Configuration

The test is currently configured with the following default load settings (customizable in the Thread Group):

-   **👥 Users (Threads)**: `20` concurrent users.
-   **⏱️ Ramp-up Period**: `5` seconds (users are spun up gradually).
-   **🔄 Loop Count**: `1` iteration per user.

---

## 🛠️ Prerequisites

Before you begin, make sure you have the following installed:

-   [Apache JMeter 5.x](https://jmeter.apache.org/download_jmeter.cgi) ☕
-   [Java Runtime Environment (JRE)](https://www.java.com/en/download/) 8 or higher 🖥️

---

## 🚀 How to Run

1.  **Clone the Repo**:
    ```bash
    git clone <your-repo-url>
    cd "performance Testing Qacart"
    ```

2.  **Open in JMeter**:
    -   Launch Apache JMeter.
    -   Click **File** > **Open** and select `Qacart Website.jmx`.

3.  **Configure (Optional)**:
    -   Modify the **User Defined Variables** if you need to point to a different environment (default is `todo.qacart.com`).

4.  **Start Testing**:
    -   Click the **Green Play Button** ▶️ in the toolbar.
    -   Watch the **View Results Tree** or **Summary Report** listeners for real-time metrics! 📊

---

## 📊 Reporting

The test plan includes pre-configured listeners to visualize your results:
-   **View Results Tree**: Detailed request/response data for debugging.
-   **Summary Report**: Aggregated metrics like Throughput and Avg Response Time.
-   **Graph Results**: Visual representation of performance over time.

---

Happy Testing! 🎯
