
## The Authorization Code Flow

1. The frontend initiates the Authorization Code Flow by calling authorization url and redirecting the user to the login page of the Janssen authorization server for user authentication.
2. Upon successful authentication, the authorization server sends an authorization `code` and a `state` to the frontend. The frontend verifies the state.
3. The frontend utilizes the authorization code to first obtain an access token (`AT1`) from the token endpoint of the authorization server.
4. With AT1, the frontend requests the User-Info in JWT format (`UJWT`) from the authorization server by calling userInfo endpoint.

```mermaid

sequenceDiagram
title The Authorization Code Flow
autonumber
actor User
Gluu Flex Admin UI->>Jans Auth Server: /authorize
Jans Auth Server->>Gluu Flex Admin UI:code
Gluu Flex Admin UI->>Jans Auth Server: /token
Note right of Gluu Flex Admin UI: code as parameter
Jans Auth Server->>Gluu Flex Admin UI: access_token
Note right of Gluu Flex Admin UI: access_token as parameter
Gluu Flex Admin UI->>Jans Auth Server: /userInfo
Jans Auth Server->>Gluu Flex Admin UI: user-info (UJWT)

```

## Accessing Config-API Endpoints

1. Admin UI Frontend calls `/createSession` endpoint of Admin UI Backend by passing User-Info JWT (UJWT) as parameter.
2. The Admin UI backend verifies the signature of the UJWT. If the signature is valid, it creates session cookie and stores the UJWT in it.
3. The session cookie is sent back to Admin UI Frontend in response and is stored in browser.
4. When making any request to Config API endpoints the Admin UI Frontend (Browser) will call `/api/proxy/{config-api-endpoint}` endpoint of Admin UI Backend. The session cookie will be automatically sent to the server with the request.
5. Admin UI Backend will verify cookie by verifying the signature if UJWT in it. 
6. If the cookie is valid then Admin UI Backend will generate client_credential token (AT2) of 30 secs validity and update_token script will add all the mapped scopes to the token based on the role obtained from the UJW.
7. This `AT2` will be used to call Config API endpoint.
8. The response obtained from Config API will be sent back to the Admin UI Frontend (Browser). 


```mermaid

sequenceDiagram
title Accessing Config-API Endpoints
autonumber
actor User
    Admin UI (Browser)->>Admin UI Backend: /createSession  
    Note right of Admin UI (Browser): userinfoJWT (UJWT)
    Admin UI Backend->>Admin UI Backend: verifies UJWT
    Admin UI Backend->>Admin UI Backend:create session cookie with user details
    Admin UI Backend->>Admin UI (Browser):session cookie
    Note right of Admin UI (Browser): store cookie in browser
    Admin UI (Browser)->>Admin UI Backend:/api/proxy/{config-api-endpoint}
    Note right of Admin UI (Browser): cookie
    Admin UI Backend->>Admin UI Backend: verify cookie
    Admin UI Backend->>Admin UI Backend:generate client_credential token (AT2) of 30 secs validity
    Admin UI Backend->>Config Api: /endpoint
    Note right of Admin UI Backend: AT2
    Config Api->>Admin UI Backend:response
    Admin UI Backend->>Admin UI (Browser):response

```

## Logout

1. On logout the Admin UI Frontend will call /end-session endpoint to invalidate the IdP session and session tokens and local session cookies from browser.
2. The Admin UI Backend session cookie will be remove by setting the age of the cookie to `0`.

```mermaid  
sequenceDiagram
title Logout
autonumber
actor User

Admin UI (Browser)->>Jans Auth Server: /jans-auth/restv1/end_session
Jans Auth Server->>Jans Auth Server: invalidate the IdP session and session tokens and cookies
Jans Auth Server->Admin UI (Browser): 
Admin UI (Browser)->>Admin UI Backend: /logout
Admin UI Backend->>Admin UI Backend: remove the session cookie setting the age of the cookie to `0`.
Admin UI Backend->>Admin UI (Browser):
```

CREATE TABLE IF NOT EXISTS "adminUISession" (
    doc_id VARCHAR(64),
    "objectClass" VARCHAR(48),
    "inum" VARCHAR(64),
    dn VARCHAR(256),
    sid VARCHAR(256),
    "jansUjwt" text,
    "jansUsrDN" VARCHAR(256),
    "creationDate" timestamp,
    exp timestamp
);