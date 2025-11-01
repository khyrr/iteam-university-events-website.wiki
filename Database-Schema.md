## 🗃️ Database Schema

```sql
-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(120) UNIQUE NOT NULL
);

-- Devices table
CREATE TABLE devices (
  id SERIAL PRIMARY KEY,
  imei VARCHAR(15) UNIQUE NOT NULL,
  status VARCHAR(10) CHECK (status IN ('allowed', 'blocked')),
  user_id INTEGER REFERENCES users(id)
);

-- SIM cards table
CREATE TABLE sim_cards (
  id SERIAL PRIMARY KEY,
  iccid VARCHAR(20) UNIQUE NOT NULL,
  user_id INTEGER REFERENCES users(id)
);
```

---