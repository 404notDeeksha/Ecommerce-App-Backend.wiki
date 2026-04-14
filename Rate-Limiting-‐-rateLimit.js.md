**“We implemented route-specific rate limiting using express-rate-limit, defining time windows and request thresholds to prevent abuse. When limits are exceeded, middleware intercepts the request and returns a structured error response without executing business logic.”**

**Ratelimiting as per Ip address:** Implemented multi-layered rate limiting (API, authentication, token refresh) to prevent brute-force attacks and abuse, improving backend security. (bcz multiple users can have same ip address)

to

**Ratelimiting as per userId:** Implemented adaptive rate limiting using user-aware key generation (user ID + IP fallback) to ensure fair usage and prevent abuse across authenticated and guest users 

// Code: keyGenerator: (req) => req.body.email || req.ip

// Basic Rate Limiter

1. General API Limiter
max: 100

👉 Means:

A user can make 100 requests in 15 minutes
After that → blocked

100 / 15 min ≈ 6–7 requests per minute

Preventing spam
Avoiding server overload

🔐 2. Auth Limiter (Login, Signup)
max: 10

Only 10 login attempts per 15 minutes

✔️ Protects against:
Brute-force attacks (trying many passwords)

🔑 3. Password Attempt Limiter
max: 3

👉 Only 3 attempts in 15 minutes
- quite strict (but good for security)

OTP verification
Password reset flows

💡 Real apps sometimes use:
3–5 attempts + temporary lock

🔄 4. Refresh Token Limiter
max: 30

👉 30 refresh attempts per 15 min

✔️ Prevents:

Token abuse
Infinite refresh loops

