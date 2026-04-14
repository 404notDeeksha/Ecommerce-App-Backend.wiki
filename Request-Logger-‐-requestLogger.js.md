# 🧠 What is your request logger doing?

You’re using **Morgan**

👉 It logs every incoming API request so you can **see what’s happening in your backend**

---

# 📦 What gets captured (your format)

Each request logs:

```
METHOD URL | STATUS | RESPONSE TIME
```

### Example:

```
GET /api/products | 200 | 45 ms
```

### Meaning:

* **METHOD** → GET / POST / PUT / DELETE
* **URL** → which endpoint was hit
* **STATUS** → success or error (200, 404, 500)
* **RESPONSE TIME** → how fast your API responded

---

# 🧪 In DEVELOPMENT

👉 Logs are written to a **file**

📁 Location:

```
/logs/access.log
```

### ✔️ So in dev:

* All requests are **stored permanently**
* You can **open and inspect history**
* Useful for debugging past issues

---

# 🚀 In PRODUCTION

👉 Logs are sent to **console (stdout)**

### ✔️ So in prod:

* Same data is logged (method, URL, status, time)
* But shown in:

  * server logs
  * deployment platform logs (Render, AWS, etc.)

👉 No file → platform captures logs automatically

---

# 🔥 Final one-line summary

* **Dev:** logs saved in file for debugging
* **Prod:** logs printed to console and captured by hosting platform
