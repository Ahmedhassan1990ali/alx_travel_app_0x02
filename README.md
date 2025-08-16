# alx_travel_app_0x02

# ALX Travel Listings API

A Django REST API for property listings, bookings, reviews, and payment processing.

## Features

- **Listings Management**: Create and manage property listings
- **Booking System**: Handle reservations with status tracking
- **Review System**: Collect and display guest reviews
- **Payment Processing**: Secure payment integration with Chapa
- **User Authentication**: JWT and session-based auth
- **Data Seeding**: Pre-populate database with sample data

## Models

### Listing
- Property details (title, description, amenities)
- Pricing and capacity info
- Host relationship

### Booking
- Date ranges and pricing
- Status tracking (pending/confirmed/completed)
- Guest and listing relationships

### Review
- Rating system (1-5 stars)
- Comments
- Linked to specific bookings

### Payment
- Transaction tracking (pending/completed/failed)
- Chapa API integration
- Booking relationship
- Amount and verification data


## Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/alx_travel_app_0x02.git
   cd alx_travel_app_0x02
   ```

2. **Set up virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your:
   - Chapa API key
   - Database credentials
   - Email settings

5. **Configure database**:
   ```bash
   python manage.py migrate
   ```

6. **Seed sample data**:
   ```bash
   python manage.py seed
   ```

7. **Start Celery worker** (for payment emails):
   ```bash
   celery -A alx_travel_app worker -l info
   ```


## API Endpoints 

### Listings  
- **GET** `/api/listings/` – List all listings  
- **POST** `/api/listings/` – Create a new listing  
- **GET** `/api/listings/{id}/` – Retrieve a listing  
- **PUT/PATCH** `/api/listings/{id}/` – Update a listing  
- **DELETE** `/api/listings/{id}/` – Delete a listing  

### Bookings  
- **GET** `/api/bookings/` – List all bookings  
- **POST** `/api/bookings/` – Create a new booking  
- **GET** `/api/bookings/{id}/` – Retrieve a booking  
- **PUT/PATCH** `/api/bookings/{id}/` – Update a booking  
- **DELETE** `/api/bookings/{id}/` – Delete a booking  

### Payments
- **POST** `/api/bookings/{id}/pay/` – Initiate payment (returns Chapa checkout URL)
- **GET** `/api/payments/verify/` – Chapa payment verification webhook

### Reviews  
- **GET** `/api/reviews/` – List all reviews  
- **POST** `/api/reviews/` – Create a review  
- **GET** `/api/reviews/{id}/` – Retrieve a review  
- **PUT/PATCH** `/api/reviews/{id}/` – Update a review  
- **DELETE** `/api/reviews/{id}/` – Delete a review  



## Usage Examples

**Get all listings**:
```bash
curl http://localhost:8000/api/listings/
```

**Create booking**:
```bash
curl -X POST http://localhost:8000/api/bookings/ \
  -H "Content-Type: application/json" \
  -d '{"listing": 1, "start_date": "2023-12-01", "end_date": "2023-12-05"}'
```

## Payment Flow

1. User creates booking
2. System initiates payment via `/api/bookings/{id}/pay/`
3. User redirected to Chapa checkout page
4. Chapa calls our verification endpoint with payment status
5. System updates booking and payment status
6. Confirmation email sent automatically

## Testing Payment

1. Use Chapa sandbox mode
2. Create test booking:
   ```bash
   curl -X POST http://localhost:8000/api/bookings/ \
     -H "Content-Type: application/json" \
     -d '{"listing": 1, "start_date": "2023-12-01", "end_date": "2023-12-05"}'
   ```

3. Initiate payment:
   ```bash
   curl -X POST http://localhost:8000/api/bookings/1/pay/
   ```

4. Complete test payment in Chapa sandbox


## Testing

Run the test suite with:
```bash
python manage.py test
```

## Seeding Data

Populate the database with sample data:
```bash
python manage.py seed
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CHAPA_SECRET_KEY` | Your Chapa API secret key |
| `CHAPA_WEBHOOK_SECRET` | Webhook verification secret |
| `EMAIL_HOST_USER` | Email service username |
| `EMAIL_HOST_PASSWORD` | Email service password |
| `CELERY_BROKER_URL` | Redis/Celery broker URL |


