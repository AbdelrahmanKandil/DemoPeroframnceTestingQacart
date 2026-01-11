# Qacart Performance Testing

This project contains a [Apache JMeter](https://jmeter.apache.org/) test plan for performance testing the Qacart Todo application (`todo.qacart.com`).

## Project Overview

The test plan simulates user activities including:
-   **User Signup**: Visiting the signup page (`/signup`).
-   **Registration**: Registering a new user via API (`POST api/v1/users/register`).
-   **Task Management**:
    -   Retrieving tasks (`GET /api/v1/tasks`).
    -   Adding a new task (`POST /api/v1/tasks`).

## Load Configuration

-   **Threads (Users)**: 20
-   **Ramp-up Period**: 5 seconds
-   **Loop Count**: 1

## Prerequisites

-   Apache JMeter 5.x installed.
-   Java Runtime Environment (JRE).

## How to Run

1.  Open `Qacart Website.jmx` in Apache JMeter GUI.
2.  Review user defined variables (e.g., `BASE_URL`).
3.  Run the test plan.
