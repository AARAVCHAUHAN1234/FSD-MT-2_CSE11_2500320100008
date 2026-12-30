# Hotel Booking System (MERN)

Manage rooms, customers and bookings using Express and MongoDB, with a React (Vite) frontend.

## Prerequisites
- Node.js and npm
- MongoDB Atlas account or local MongoDB

## Setup

### Backend
```bash
cd backend
npm install
```
Create `backend/.env`:
```env
MONGO_URI=your_mongodb_connection_string
```
Run the server (http://localhost:3000):
```bash
node server.js
```

### Frontend
In a second terminal, from the project root:
```bash
cd frontend
npm install
npm run dev
```

## API Endpoints
| Resource  | Create / List             | Get, update, delete by ID    |
|-----------|---------------------------|------------------------------|
| Rooms     | POST, GET `/api/rooms`    | `/api/rooms/:roomNumber`     |
| Customers | POST, GET `/api/customers`| `/api/customers/:customerId` |
| Bookings  | POST, GET `/api/bookings` | GET, PUT `/api/bookings/:bookingId` |

Cancel a booking: `DELETE /api/bookings/:bookingId/cancel`