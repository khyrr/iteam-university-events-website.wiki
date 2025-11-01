## 🔌 API Endpoints

### IMEI Verification
- POST /verify/imei

Request:
```json
{
  "imei": "356938035643809"
}
```

Response:
```json
{
  "status": "allowed",
  "message": "Device authorized on network"
}
```

### ICCID Lookup
- GET /sim/{iccid}

Response:
```json
{
  "iccid": "8934801234567890123",
  "user_id": 2,
  "linked_devices": ["356938035643809"]
}
```

### Add Device
- POST /devices

Request:
```json
{
  "imei": "356938035643809",
  "status": "allowed",
  "user_id": 1
}
```

---