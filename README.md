# UPI Offline Mesh — Demo

A Spring Boot backend that demonstrates **offline payment transmission through a Bluetooth-style mesh network**. Imagine being in a basement with zero internet connectivity. You want to send your friend ₹500. Your phone encrypts the payment, broadcasts it to nearby phones, and the packet hops from device to device until a phone with internet connectivity uploads it to the backend. The backend decrypts, deduplicates, and settles the payment.

This repository contains the server-side implementation of the system, along with a software simulator of the mesh network. The complete flow can be demonstrated on a single laptop without requiring actual Bluetooth hardware.

## About This Fork

This repository is a fork of [UPI_Without_Internet](https://github.com/perryvegehan/UPI_Without_Internet).

It explores a simulated offline payment system built using Java and Spring Boot, demonstrating mesh-based communication, secure payment transmission, and deferred transaction settlement.

This fork includes additional backend validation and experimentation with the existing payment settlement workflow.

## Table of Contents

1. [About This Fork](#about-this-fork)
2. [What This Demo Proves](#what-this-demo-proves)
3. [How to Run It](#how-to-run-it)
4. [The Demo Flow](#the-demo-flow-step-by-step)
5. [Architecture](#architecture)
6. [The Three Hard Problems and How They're Solved](#the-three-hard-problems-and-how-theyre-solved)
7. [File-by-File Walkthrough](#file-by-file-walkthrough)
8. [Additional Backend Validation](#additional-backend-validation)
9. [API Reference](#api-reference)
10. [Tests](#tests)
11. [What's Not Real and What Would Change for Production](#whats-not-real-and-what-would-change-for-production)
12. [Honest Limitations of the Concept](#honest-limitations-of-the-concept)
13. [Troubleshooting](#troubleshooting)

---

## What This Demo Proves

The system demonstrates three important concepts:

1. **Secure payment transmission:** A payment can travel from the sender to the backend through intermediary devices without those devices being able to read or modify its encrypted contents. This uses hybrid RSA and AES-GCM encryption.
2. **Duplicate transaction prevention:** Even if the same payment reaches the backend multiple times, it is designed to settle only once through idempotency.
3. **Tampering and replay protection:** Tampered or previously processed packets are rejected before they can cause duplicate settlement.

These operations can be explored through the interactive dashboard.

---

## How to Run It

### Prerequisites

- JDK 17 or newer installed and available on PATH.
- Java configured correctly. Check using `java -version`.

The Maven wrapper included in the repository handles Maven dependencies.

### Run on Windows

Open PowerShell in the project folder and execute:

```powershell
.\mvnw.cmd spring-boot:run
```

The first run downloads Maven and the required dependencies. Subsequent runs should start faster.

### Run on Mac/Linux

```bash
./mvnw spring-boot:run
```

### Open the Dashboard

Once the application starts successfully, open:

[http://localhost:8080](http://localhost:8080/)

The interactive dashboard allows you to simulate the payment and mesh-network workflow.

### Stop the Server

Press `Ctrl + C` in the terminal.

### Run the Tests

On Windows:

```powershell
.\mvnw.cmd test
```

On Mac/Linux:

```bash
./mvnw test
```

---

## The Demo Flow (Step by Step)

The dashboard provides buttons to demonstrate the complete payment pipeline.

### Step 1 — Compose a Payment

Choose the sender, receiver, amount, and PIN. Click **Inject into Mesh**.

What happens:

- The server simulates the sender's phone.
- It creates a `PaymentInstruction` containing the sender, receiver, amount, nonce, and timestamp.
- The payment instruction is encrypted using hybrid encryption.
- The encrypted data is wrapped in a `MeshPacket` with a time-to-live (TTL) value.
- The packet is injected into a virtual device.

### Step 2 — Run Gossip Rounds

Click **Run Gossip Round**.

Devices holding a packet broadcast it to other simulated devices. The TTL decreases as the packet moves through the mesh.

This simulates how a payment packet could travel between nearby devices without requiring every device to have an internet connection.

### Step 3 — Bridge Node Uploads to Backend

Click **Bridges Upload to Backend**.

The virtual bridge device represents a device that has internet connectivity.

It uploads the encrypted payment packet to:

`/api/bridge/ingest`

The backend performs the following operations:

1. Calculates the SHA-256 hash of the ciphertext.
2. Checks the idempotency cache to identify duplicate packets.
3. Decrypts the packet using the server's RSA private key.
4. Checks the timestamp for freshness.
5. Processes the payment through the settlement service.
6. Updates the account balances and transaction ledger if settlement succeeds.

### Step 4 — Demonstrate Idempotency

The system includes a concurrency test that sends the same packet through multiple threads simultaneously.

The purpose is to demonstrate that duplicate deliveries should not result in multiple settlements.

Run the following test:

```powershell
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

The test verifies that only one delivery settles and the duplicate deliveries are rejected.

---

## Architecture

```text
                 SENDER PHONE (OFFLINE)
                          |
                          v
                  PaymentInstruction
                          |
                          v
                    Encryption
                          |
                          v
                      MeshPacket
                          |
                          v
                 Simulated Mesh Network
                          |
                  Device-to-device hops
                          |
                          v
                    Bridge Device
                          |
                  Internet Connectivity
                          |
                          v
                  SPRING BOOT BACKEND
                          |
                          v
                 /api/bridge/ingest
                          |
                          v
                  SHA-256 Hashing
                          |
                          v
                  Idempotency Check
                          |
                          v
                    Decryption
                          |
                          v
                  Freshness Validation
                          |
                          v
                 Payment Settlement
                          |
                          v
                 Account Balance Update
                          |
                          v
                 Transaction Ledger
```

---

## The Three Hard Problems and How They're Solved

### Problem 1: Untrusted Intermediaries

A payment packet may pass through other people's devices. How can the system prevent those devices from reading or modifying the payment information?

**Solution: Hybrid Encryption (RSA-OAEP + AES-256-GCM).**

The payment data is encrypted using AES-256-GCM. The AES key is then encrypted using RSA-OAEP.

The process:

1. Generate a fresh AES-256 key.
2. Encrypt the payment data using AES-256-GCM.
3. Encrypt the AES key using RSA-OAEP.
4. Send the encrypted data through the simulated mesh network.

AES-GCM also provides authentication, allowing the backend to detect ciphertext tampering during decryption.

### Problem 2: Duplicate Payment Delivery

Multiple bridge devices may receive the same payment packet and upload it to the backend.

Without duplicate protection, the same payment could potentially be processed more than once.

**Solution: Idempotency using SHA-256 and ConcurrentHashMap.**

The backend calculates a SHA-256 hash of the ciphertext.

It uses:

```java
seen.putIfAbsent(packetHash, now);
```

`ConcurrentHashMap.putIfAbsent()` is atomic. This means only one concurrent request can successfully claim a particular hash.

Other requests with the same hash are identified as duplicates.

In a production distributed environment, a shared system such as Redis could be used instead of an in-memory cache.

### Problem 3: Replay Attacks

An attacker could attempt to resend a previously captured payment packet.

**Solution: Timestamp and Nonce Validation.**

The encrypted payment instruction contains:

- `signedAt`: Timestamp associated with the payment.
- `nonce`: A unique UUID associated with the payment instruction.

The backend checks the timestamp to reject stale payment packets.

The idempotency mechanism also helps prevent the same packet from being settled repeatedly.

---

## File-by-File Walkthrough

```text
upi-offline-mesh/
|
|-- pom.xml
|-- mvnw
|-- mvnw.cmd
|-- README.md
|
|-- src/main/
|   |
|   |-- resources/
|   |   |-- application.properties
|   |   |-- templates/dashboard.html
|   |
|   |-- java/com/demo/upimesh/
|       |
|       |-- UpiMeshApplication.java
|       |
|       |-- model/
|       |   |-- Account.java
|       |   |-- AccountRepository.java
|       |   |-- Transaction.java
|       |   |-- TransactionRepository.java
|       |   |-- MeshPacket.java
|       |   |-- PaymentInstruction.java
|       |
|       |-- crypto/
|       |   |-- ServerKeyHolder.java
|       |   |-- HybridCryptoService.java
|       |
|       |-- service/
|       |   |-- DemoService.java
|       |   |-- VirtualDevice.java
|       |   |-- MeshSimulatorService.java
|       |   |-- IdempotencyService.java
|       |   |-- SettlementService.java
|       |   |-- BridgeIngestionService.java
|       |
|       |-- controller/
|       |   |-- ApiController.java
|       |   |-- DashboardController.java
|       |
|       |-- config/
|           |-- AppConfig.java
|
|-- src/test/java/com/demo/upimesh/
    |-- IdempotencyConcurrencyTest.java
```

### Important Components

- **Spring Boot:** Backend application framework.
- **Spring Data JPA:** Database interaction.
- **H2:** In-memory database used for the demo.
- **HybridCryptoService:** Handles RSA and AES encryption/decryption.
- **MeshSimulatorService:** Simulates device-to-device packet transmission.
- **IdempotencyService:** Prevents duplicate packet processing.
- **SettlementService:** Handles payment settlement and account balance updates.
- **BridgeIngestionService:** Coordinates packet validation, decryption, and settlement.

---

## Additional Backend Validation

This fork includes an additional validation in `SettlementService.java`.

### Self-Transfer Validation

The backend checks whether the sender and receiver VPAs are the same.

```java
if (sender.getVpa().equalsIgnoreCase(receiver.getVpa())) {
    throw new IllegalArgumentException(
        "Sender and receiver cannot be the same");
}
```

This prevents a payment request from being processed when the sender and receiver are the same account.

### Positive Amount Validation

The existing settlement logic also checks that the transaction amount is greater than zero.

```java
if (amount.signum() <= 0) {
    throw new IllegalArgumentException("Amount must be positive");
}
```

These validations help reject invalid payment requests before the settlement operation proceeds.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/api/server-key` | Server RSA public key |
| GET | `/api/accounts` | Account balances |
| GET | `/api/transactions` | Recent transactions |
| GET | `/api/mesh/state` | Current mesh state |
| POST | `/api/demo/send` | Simulate sending a payment |
| POST | `/api/mesh/gossip` | Run a mesh gossip round |
| POST | `/api/mesh/flush` | Upload packets through bridge devices |
| POST | `/api/mesh/reset` | Reset mesh and idempotency state |
| POST | `/api/bridge/ingest` | Receive and process bridge packets |
| GET | `/h2-console` | H2 database console |

### Example Request for `/api/bridge/ingest`

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3
```

Example JSON:

```json
{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-encrypted-data"
}
```

---

## Tests

Run the test suite on Windows:

```powershell
.\mvnw.cmd clean test
```

The existing test suite includes:

- **encryptDecryptRoundTrip:** Checks that encrypted data can be decrypted correctly.
- **tamperedCiphertextIsRejected:** Checks that modified ciphertext is rejected.
- **singlePacketDeliveredByThreeBridgesSettlesExactlyOnce:** Checks that concurrent duplicate deliveries result in exactly one settlement.

The self-transfer validation has been added to the settlement logic; a dedicated automated test for this additional validation is still to be added.

---

## What's NOT Real and What Would Change for Production

This is an educational simulation, not a production payment system.

| Demo Implementation | Possible Production Approach |
|---|---|
| H2 in-memory database | PostgreSQL or MySQL |
| ConcurrentHashMap for idempotency | Shared Redis-based idempotency |
| RSA keypair generated at startup | Secure key management using an HSM or KMS |
| Server-side payment simulation | Client-side implementation on mobile devices |
| Software-simulated mesh | Actual BLE or Wi-Fi Direct communication |
| Demo settlement service | Integration with authorized banking infrastructure |
| No bridge authentication | Mutual TLS or signed bridge credentials |
| Seeded demo accounts | Properly managed user accounts and verification |
| No rate limiting | Rate limits and abuse protection |

There is no actual NPCI or bank integration in this project.

---

## Honest Limitations of the Concept

The design has several important limitations:

1. **Balance verification:** The receiver cannot independently verify that the sender has sufficient funds while both devices are offline. The backend checks the balance when the packet eventually reaches it.
2. **Double spending:** A sender could attempt to create multiple payments while offline. The backend would have to resolve these when the packets arrive.
3. **Bluetooth limitations:** Real Bluetooth communication between phones requires additional mobile development and device-level handling. This project simulates that communication in software.
4. **Privacy and security:** Although the packet contents are encrypted, carrying payment packets through intermediary devices introduces metadata and operational security considerations.
5. **Production readiness:** Real banking integration, authentication, secure key management, fraud prevention, and regulatory compliance would all be necessary before such a system could be deployed.

The project is best understood as a **mesh-routed deferred settlement simulation**, rather than a fully functional real-time offline UPI implementation.

---

## Troubleshooting

**Java is not recognized**

Install JDK 17 or newer and configure your PATH.

**Port 8080 is already in use**

Change the server port in `application.properties`.

**Maven wrapper is not recognized**

In PowerShell, prefix the command with `.\`:

```powershell
.\mvnw.cmd spring-boot:run
```

**Tests fail**

Check the complete Maven error output to identify the failing test before making changes.

---

