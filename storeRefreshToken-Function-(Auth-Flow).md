## 1️⃣ Purpose

* Store **refresh token** in DB for a user
* Enables:

  * session persistence
  * token rotation
  * logout / revoke control
  * multiple device login support

---

## 2️⃣ Function Signature

```js
storeRefreshToken(userId, refreshToken)
```

* `userId` → identifies user
* `refreshToken` → long-lived auth token

---

## 3️⃣ Expiry Handling

* Creates expiry:

  * `current date + 7 days`
* Stored as:

  ```js
  expiresAt: Date
  ```
* Ensures token is **time-limited**

---

## 4️⃣ Database Operation

```js
User.updateOne(
  { userId },
  {
    $push: {
      refreshTokens: { token, expiresAt }
    }
  },
  { upsert: true }
);
```

### Key parts:

* `{ userId }` → find user
* `$push` → add token to array
* `{ token, expiresAt }` → store token + expiry
* `upsert: true` → create user if not exists

---

## 5️⃣ Why `$push` (Important Design Choice)

* Allows **multiple refresh tokens per user**
* Supports:

  * multiple devices (mobile, laptop, etc.)
  * parallel sessions

---

## 6️⃣ Flow (Login → Token Storage → Usage)

### 🔹 On Login:

1. User logs in
2. Backend generates:

   * access token (short-lived)
   * refresh token (long-lived)
3. Call:

   ```js
   storeRefreshToken(userId, refreshToken)
   ```
4. Token saved in DB

---

### 🔹 On Subsequent Requests:

* Access token used for API calls

---

### 🔹 When Access Token Expires:

1. Frontend sends refresh token
2. Backend:

   * verifies token exists in DB
   * checks expiry
3. If valid:

   * issues new access token (and optionally new refresh token)

---

### 🔹 If User Logs In Again:

* New refresh token is generated
* Stored again via `$push`
* Old tokens still exist (unless manually cleared)

---

## 7️⃣ Logout Flow (Expected)

* Remove specific refresh token from DB
* Prevent reuse

---

## 8️⃣ Why This is Useful

* ✅ Secure session management
* ✅ Token revocation possible
* ✅ Detect token reuse attacks
* ✅ Supports multiple active sessions
* ✅ Better than stateless-only JWT approach

---

## 9️⃣ Summary (One-liner)

👉 Stores refresh tokens with expiry in DB to enable **secure, multi-device, controllable authentication sessions**

