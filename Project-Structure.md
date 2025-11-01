## 📁 Project Structure

```bash
imei-verification-system/
│
├── app/
│   ├── main.py              # Entry point
│   ├── models.py            # SQLAlchemy models
│   ├── schemas.py           # Pydantic schemas
│   ├── database.py          # DB connection
│   ├── crud.py              # CRUD operations
│   ├── routes/
│   │   └── imei.py          # API routes
│   ├── utils/
│   │   └── auth.py          # JWT utilities
│   └── config.py            # Env variables
│
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env
└── README.md
```

---