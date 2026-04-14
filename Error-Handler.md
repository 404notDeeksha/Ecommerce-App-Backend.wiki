# **Middleware** - Central Err Handler

```
const errorHandler = (err, req, res, next) => {
  console.error(err.stack);   

  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message: process.env.NODE_ENV === "production"
  ? "Something went wrong"
  : err.message
  });
};
```

Avoids repetition of try catch err block
Any error passed using next(err)
Any thrown error (in async handlers if handled properly)

➡️ will eventually land here