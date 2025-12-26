This document outlines the authentication flow for the MiniAmazon.

## Overview

In **MiniAmazon**, we use **JSON Web Tokens (JWT)** for secure, stateless authentication.  By utilizing JWT (JSON Web Tokens), we ensure that the application remains scalable while strictly enforcing permissions between Buyers and Sellers. We chose JWT as our primary authentication mechanism based on the following priorities:
- **Rapid Development (MVP Focus)**: Compared to setting up complex session management with Redis or implementing OAuth2/OpenID, JWT is faster to implement for both frontend and backend, allowing us to focus on core business logic.
- **Statelessness**: This ensures our server doesn't need to store session data in memory, which simplifies deployment and avoids session-syncing issues during early-stage development.
- **Simplicity vs. Security**: While more complex strategies (like Refresh Tokens or HttpOnly Cookies) offer higher security, we opted for the Standard JWT + LocalStorage approach to maintain a lean codebase for the training phase


## JWT Authentication

<img width="1647" height="903" alt="tmp" src="https://github.com/user-attachments/assets/b14d621f-a8b1-496e-ad8b-efb68e96a6a6" />


## Sign-in Flow
The Sign-in Flow serves as the primary entry point for users to access the MiniAmazon platform. It is designed as a secure, automated loop that ensures users are authenticated and then directed to the correct environment based on their specific account permissions. The whole process involves the interaction between the user, the client-side application, and the server-side API.

### Participant Roles
-   **User:** The person interacting with the UI.   
-   **Frontend (React):** Handles UI state, real-time validation, and local data persistence. 
-   **Backend (Node.js/Express):** Handles security, database lookups, and token generation.

### Step-by-Step Process

``` mermaid
graph TD
    Start((Start)) --> Input[User enters Email & Password]
    Input -->  FE_Val[Frontend Validation]
    FE_Val--Enable --> LoginBtn
    Input --> LoginBtn[User clicks Login Button]
    LoginBtn  --> Post[1.Frontend POST to Backend /api/auth/login]
    
    Post --> BE_Ver{2. Backend Verification}
    BE_Ver -- Failed --> BE_Err[Return Error: 'Invalid Credentials']
    BE_Err --> ShowErr[4.1 Frontend shows error message to user]
    ShowErr -->  End1((Login Process Restart))
    
    BE_Ver -- Success --> IssueToken[Backend issues JWT including User Role]
    
    IssueToken --> Persistence[4.2.1 Frontend stores Token in localStorage]
    Persistence --> RoleCheck{4.2.2 Frontend Check User Role}
    
    RoleCheck -- Buyer --> BuyerHome[Redirect to /buyer-dashboard]
    RoleCheck -- Seller --> SellerHome[Redirect to /seller-dashboard]
    
    BuyerHome --> End((Login Process Finished))
    SellerHome --> End
```

As illustrated by the diagram above, there are five major steps: 

#### 1. Input & Real-time Validation (**User & Frontend**)
-   The **User** enters their credentials (Email and Password).
-   The **Frontend** performs continuous validation. As long as the input is invalid (e.g., incorrect email format), the **Frontend** keeps the "Login" button disabled.   
-   Once the **Frontend** confirms the input meets the requirements, it enables the **Login Button**.

#### 2. Authentication Request (**User & Frontend**)
-   The **User** clicks the enabled "Login" button.  
-   The **Frontend** captures the data and sends a **POST** request to the `/api/auth/login` endpoint on the **Backend**.
#### 3. Credential Verification (**Backend**)
-   The **Backend** receives the credentials and queries the database.
-   **On Verification Failure:** The **Backend** returns a `401 Unauthorized` or specific `Invalid Credentials` error.
-   **On Verification Success:** The **Backend** generates a **JWT (JSON Web Token)**. This token contains the user's unique ID and, critically, their **User Role** (Buyer or Seller).

#### 4. Response Handling (**Frontend**)
Depending on the **Backend** result, the **Frontend** executes one of two paths:

-   **Path 4.1: Error Handling**
    -   If the **Backend** returns an error, the **Frontend** displays a clear message (e.g., "Invalid email or password") to the **User**.    
    -   The process restarts, allowing the **User** to correct their input.        
-   **Path 4.2: Success & Persistence**    
    -   **4.2.1 Storage:** The **Frontend** stores the received JWT in `localStorage` to maintain a persistent session.        
    -   **4.2.2 Role Check:** The **Frontend** parses the response to identify the **User Role**.
        
#### 5. Role-Based Redirection (**Frontend & User**)
-   Based on the role check, the **Frontend** performs an internal redirect:
    -   **Buyers** are sent to the `/buyer-dashboard`.      
    -   **Sellers** are sent to the `/seller-dashboard`.       
-   The **User** sees their specific dashboard, and the login process is officially finished.

### Interactions over time

The following sequence diagram visualizes the interactions between these three participants over time. 
```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant Backend

    Note over User, Frontend: 1. Input & Real-time Validation
    User->>Frontend: Enter Email & Password
    loop Every Keystroke
        Frontend->>Frontend: Validate Format (Regex)
    end
    Frontend-->>User: Enable Login Button (if valid)

    Note over User, Backend: 2. Authentication Request
    User->>Frontend: Click Login Button
    Frontend->>Backend: POST /api/auth/login {email, password}

    Note over Backend: 3. Backend Verification
    Backend->>Backend: Query DB & Verify Password
    
    alt Credentials Invalid
        Backend-->>Frontend: Return 401 Unauthorized (Error)
        Frontend-->>User: Show "Invalid Credentials" Message
    else Credentials Valid
        Backend->>Backend: Generate JWT (Include User ID & Role)
        Backend-->>Frontend: Return 200 OK {token, role}
        
        Note over Frontend: 4. Persistence & Routing
        Frontend->>Frontend: Save Token to localStorage
        
        alt is Buyer
            Frontend->>User: Redirect to /buyer-dashboard
        else is Seller
            Frontend->>User: Redirect to /seller-dashboard
        end
    end
```
This sequence diagram illustrates the Synchronous Validation and Asynchronous Authentication phases of MiniAmazon. It highlights the separation of concerns: the Frontend manages user interaction and routing, while the Backend manages data integrity and security through JWT issuance.



