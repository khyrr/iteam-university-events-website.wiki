## 🧩 Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/imei-verification-system.git
cd imei-verification-system
```

### 2. Configure environment variables
Create a `.env` file with the following contents:
```env
DATABASE_URL=postgresql://postgres:password@db:5432/imei_db
JWT_SECRET=your_secret_key
```

### 3. Build and start with Docker
```bash
docker-compose up --build -d
```

### 4. Access the API
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

---