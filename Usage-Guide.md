## 🧭 Usage Guide

- The MSC queries the `/verify/imei` endpoint when a device attaches to the network.
- The API checks the IMEI against the PostgreSQL database.
- The API returns a JSON response:
  - `allowed` — the device is authorized.
  - `blocked` — the device is blacklisted.
- The MSC allows or denies registration based on the API response.

Example cURL request:
```bash
curl -X POST http://localhost:8000/verify/imei \
     -H "Content-Type: application/json" \
     -d '{"imei": "356938035643809"}'
```

---