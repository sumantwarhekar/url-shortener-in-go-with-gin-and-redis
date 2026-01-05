# 🔗 URL Shortener - Go, Gin & Redis

This repository contains a high-performance URL shortener service built using the **Go** programming language, the **Gin** web framework, and **Redis** for lightning-fast data persistence.

The project demonstrates how to build a scalable microservice that handles URL mapping, custom short-link generation, and high-speed redirection. It serves as a practical implementation of backend development principles in the Go ecosystem.

## 🚀 Project Overview

The service provides a RESTful API to transform long, cumbersome URLs into short, shareable links. By leveraging Redis, it ensures that lookups and redirections happen with minimal latency.

### Key Topics Covered:

*   **RESTful API Design:** Implementing endpoints with the **Gin Gonic** framework for handling JSON requests and redirects.
*   **Redis Integration:** Using the `go-redis` client to manage key-value pairs with expiration policies (`CacheDuration`).
*   **Hashing & Encoding:** Implementing a custom shortening algorithm using **SHA-256** hashing and **Base58** encoding (Bitcoin style) to ensure unique, human-readable links.
*   **Project Architecture:** Organizing code into a clean, modular structure with separate packages for `handler`, `shortener`, and `store`.
*   **Concurrency & Context:** Utilizing Go's `context` package to handle asynchronous database operations safely.
*   **Error Handling:** Implementing robust error management for database connections and API request validation.

## ✨ Features & Learning Objectives

The code in this repository demonstrates the following core backend skills:

*   **Custom Shortlink Generation:** Creating unique 8-character identifiers by hashing the original URL combined with a User ID.
*   **High-Speed Redirection:** Performing 302 redirects by retrieving the original URL from Redis in O(1) time.
*   **Data Persistence:** Configuring a Redis store to maintain URL mappings with a configurable TTL (Time To Live).
*   **Request Validation:** Using Gin's binding tags (e.g., `binding:"required"`) to ensure API integrity.
*   **Modular Design:** Decoupling the storage engine from the business logic, making it easy to swap Redis for another database if needed.

## 🛠️ API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/` | Health check and welcome message. |
| **POST** | `/create-short-url` | Generate a short URL. Requires `long_url` and `user_id` in JSON body. |
| **GET** | `/:shortUrl` | Redirect to the original long URL. |

## 🔧 Setup & Usage

### Prerequisites
- [Go](https://go.dev/doc/install) (1.16+)
- [Redis](https://redis.io/docs/getting-started/) (Running on `localhost:6379`)

### Running the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/sumantwarhekar/url-shortener-in-go-with-gin-and-redis.git
   ```
2. Install dependencies:
   ```bash
   go mod download
   ```
3. Run the application:
   ```bash
   go run main.go
   ```
4. The server will start on `http://localhost:9808`.