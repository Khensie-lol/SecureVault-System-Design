# SecureVault-System-Design
Software Requirements Specification and System Architecture for SecureVault, a zero-knowledge password manager.
# SecureVault: Systems Analysis & Design

## 📖 Overview
SecureVault is a cross-platform, zero-knowledge password manager designed to provide users with a secure, accessible way to manage their credentials. This repository contains the formal Software Requirements Specification (SRS), UML architecture, and threat models for the initial release.

---

## 1. Software Requirements Specification (SRS)

### 1.1 Problem Statement & Project Scope
**Problem Statement:** 
Users struggle to remember complex, unique passwords for multiple services, leading to insecure practices like password reuse or storing credentials in plaintext documents. Existing tools are often fragmented or lack transparent security architectures, leaving users vulnerable to credential-stuffing attacks.

**Project Scope:**
*   **In Scope:** SecureVault will be a cross-platform (Windows/Mac/Web) password manager that securely stores user credentials using zero-knowledge, AES-256 encryption. The scope includes a secure vault, a built-in password generator, and browser extensions for auto-fill.
*   **Out of Scope:** Enterprise-level team sharing features, hardware security key integration (e.g., YubiKey), and offline-only modes are excluded from this initial release.

### 1.2 Requirements

#### Functional Requirements
*   The system must allow users to register and log in using a Master Password.
*   The system must encrypt all stored data using AES-256 before saving it to the database.
*   The system must provide a password generator allowing users to specify length and character types.
*   The system must allow users to create, read, update, and delete (CRUD) vault entries (e.g., website URL, username, password).
*   The system must automatically lock the vault after 5 minutes of user inactivity.
*   The system must sync vault data securely across user devices.

#### Non-Functional Requirements
*   **Security:** The system must use Zero-Knowledge Architecture (the server never sees the Master Password or unencrypted data). All data in transit must use TLS 1.3.
*   **Performance:** The system must decrypt and display the vault in under 1.5 seconds. The application must not exceed 200MB of RAM usage during normal operation.
*   **Usability:** The system must be accessible via a browser extension with a one-click auto-fill feature. The UI must pass WCAG 2.1 Level AA accessibility standards.
*   **Reliability:** The system must have 99.9% uptime for cloud sync services.

### 1.3 Threat Model
| Threat | Vulnerability | Mitigation |
| :--- | :--- | :--- |
| **Brute Force Attack** | An attacker uses automated tools to guess the Master Password by trying millions of combinations. | Implement rate-limiting (exponential backoff after 5 failed attempts) and use a slow hashing algorithm like Argon2id for password verification. |
| **Man-in-the-Middle (MitM)** | An attacker intercepts network traffic between the user's device and the server to steal credentials. | Enforce HTTPS across the entire application using TLS 1.3. Implement HTTP Strict Transport Security (HSTS) and Certificate Pinning. |
| **SQL Injection (SQLi)** | An attacker inputs malicious SQL code into login or search fields to bypass authentication or dump the database. | Use Parameterized Queries (Prepared Statements) for all database interactions. Implement strict input validation and use an ORM. |

---

## 2. System Architecture (UML Diagrams)

### 2.1 Use Case Diagram
The following diagram illustrates the interaction between the primary Actor (User) and the SecureVault system. The user must authenticate (`<<include>>` relationship) before adding, viewing, or deleting entries.

```mermaid
flowchart LR
    %% Actor
    User((👤 User))

    %% System Boundary
    subgraph SecureVault [SecureVault System]
        direction TB
        UC1([Login])
        UC2([Add Entry])
        UC3([View Entry])
        UC4([Delete Entry])
    end

    %% Associations
    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4

    %% Include Relationships
    UC2 -. "<<include>>" .-> UC1
    UC3 -. "<<include>>" .-> UC1
    UC4 -. "<<include>>" .-> UC1
### 2.1 Use Case Diagram
```mermaid
flowchart LR
    %% Actor
    User((👤 User))

    %% System Boundary
    subgraph SecureVault [SecureVault System]
        direction TB
        UC1([Login])
        UC2([Add Entry])
        UC3([View Entry])
        UC4([Delete Entry])
    end

    %% Associations
    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4

    %% Include Relationships
    UC2 -. "<<include>>" .-> UC1
    UC3 -. "<<include>>" .-> UC1
    UC4 -. "<<include>>" .-> UC1

### For the Class Diagram:

```markdown
### 2.2 Class Diagram
```mermaid
classDiagram
    class User {
        -String userId
        -String username
        -String masterPasswordHash
        +login()
        +logout()
    }

    class VaultEntry {
        -String entryId
        -String websiteUrl
        -String encryptedPassword
        +createEntry()
        +deleteEntry()
    }

    class EncryptionService {
        -String algorithm
        +encryptData()
        +decryptData()
    }

    class DatabaseConnection {
        -String connectionString
        +connect()
        +executeQuery()
    }

    %% Relationships
    User "1" --> "0..*" VaultEntry : Owns
    VaultEntry ..> EncryptionService : <<uses>>
    VaultEntry --> DatabaseConnection : Saves to
    User --> DatabaseConnection : Authenticates via
