# System Design

## Use Case

### Customer

- Register
- Login
- Search Hotel
- View Room
- Book Room
- Cancel Booking
- View Booking History

### Admin

- Login
- Manage Hotel
- Manage Room
- Manage Booking
- Manage Customer

---

## Database Design

### User

| Field | Type |
|-------|------|
| UserID | Integer |
| Name | Varchar |
| Email | Varchar |
| Password | Varchar |

### Hotel

| Field | Type |
|-------|------|
| HotelID | Integer |
| HotelName | Varchar |
| Address | Text |

### Room

| Field | Type |
|-------|------|
| RoomID | Integer |
| HotelID | Integer |
| RoomType | Varchar |
| Price | Decimal |

### Booking

| Field | Type |
|-------|------|
| BookingID | Integer |
| UserID | Integer |
| RoomID | Integer |
| BookingDate | Date |
| Status | Varchar |