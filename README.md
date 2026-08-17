# Deferred Payment Processing System

A backend system designed to handle deferred transactions in low-connectivity environments using a queue-based architecture.

## 🚀 Overview
This project simulates a payment system where transactions are not processed instantly but are stored locally and synchronized once connectivity is restored. It ensures reliability, fault tolerance, and consistency in unstable network conditions.

## ⚙️ Features
Hybrid RSA-2048 + AES-256-GCM encryption — the payment payload is confidential and tamper-evident the entire time it's held by untrusted intermediate devices.
Atomic, exactly-once settlement — ConcurrentHashMap.putIfAbsent



🛠️ Tech Stack
Java 17, Spring Boot 3.3.5 (Spring Web, Spring Data JPA, Thymeleaf, Bean Validation)
H2 (in-memory) — zero-setup persistence for local demo purposes

📌 How It Works
A sender's device builds a payment instruction and encrypts it: a fresh AES-256 key encrypts the payload, and that AES key is itself encrypted with the backend's RSA public key.
The backend decrypts, checks the packet isn't stale or forged, and settles the payment against the ledger (or records it as rejected, e.g. insufficient balance).

## 📊 Future Improvements
- Add Redis for caching
- Implement rate limiting
- Add authentication (JWT)
- Real-time monitoring dashboard

## 💡 Use Case
Useful as a reference for systems operating with intermittent or no connectivity — rural/low-network payments, disaster-response scenarios, and offline-first distributed transaction systems in general.

## 🧑‍💻 Author
Raghav Sood
