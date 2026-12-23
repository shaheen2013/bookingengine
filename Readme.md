# Booking Engine

A small Django REST Framework project that models hotel and apartment listings and exposes them through one read-only API endpoint.

## Tech stack

- Python 3.9
- Django 3.2
- Django REST Framework 3.12
- SQLite

## Data model

| Model | Purpose |
| --- | --- |
| `Listing` | A hotel or apartment, with title, country and city |
| `HotelRoomType` | A room type that belongs to a hotel |
| `HotelRoom` | A numbered room of a given type |
| `BookingInfo` | The price of a listing or of a hotel room type |
| `BookedListing` | A blocked date range (check-in and check-out) for a listing |

All models can be managed in the Django admin.

## Getting started

```bash
git clone https://github.com/shaheen2013/bookingengine.git
cd bookingengine

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
pip install moment              # used by the API, not yet in requirements.txt

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Admin: http://localhost:8000/admin/

## API

### `GET /api/v1/units/`

Returns the listings.

| Query parameter | Example | Intended use |
| --- | --- | --- |
| `max_price` | `100` | Only listings at or below this price |
| `check_in` | `2021-12-09` | Start of the requested stay |
| `check_out` | `2021-12-12` | End of the requested stay |

Example request:

```
http://localhost:8000/api/v1/units/?max_price=100&check_in=2021-12-09&check_out=2021-12-12
```

Example response:

```json
[
  {
    "listing_type": "Apartment",
    "title": "Luxurious Studio",
    "country": "UK",
    "city": "London",
    "price": 40.00
  }
]
```

## Known limitations

- The `max_price`, `check_in` and `check_out` filters are not applied yet: the endpoint currently returns every listing.
- Hotels return `price: null`, because hotel prices are stored on room types and the serializer reads only the listing's own price.
- There are no automated tests yet.
- The settings are for local development only (`DEBUG = True`, secret key in the source).
