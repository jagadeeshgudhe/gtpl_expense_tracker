# Expense API

A Django 5 + Django REST Framework project for tracking user expenses.

## Setup Commands

1. **Create a virtual environment:**
```bash
python -m venv venv
```

2. **Activate the virtual environment:**
   - On Windows:
   ```bash
   venv\Scripts\activate
   ```
   - On macOS/Linux:
   ```bash
   source venv/bin/activate
   ```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Run migrations:**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Create a superuser (optional, for admin access):**
```bash
python manage.py createsuperuser
```

6. **Run the development server:**
```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`

## API Endpoints

- `GET/POST /api/expenses/` - List all expenses or create a new expense
- `GET/PUT/PATCH/DELETE /api/expenses/<id>/` - Retrieve, update, or delete a specific expense

## Example API Usage

**Create an expense:**
```bash
POST /api/expenses/
Content-Type: application/json

{
    "title": "Lunch",
    "amount": "15.50",
    "category": "FOOD",
    "description": "Lunch at restaurant"
}
```

**List all expenses:**
```bash
GET /api/expenses/
```

**Get a specific expense:**
```bash
GET /api/expenses/1/
```

**Update an expense:**
```bash
PUT /api/expenses/1/
Content-Type: application/json

{
    "title": "Dinner",
    "amount": "25.00",
    "category": "FOOD",
    "description": "Updated description"
}
```

**Delete an expense:**
```bash
DELETE /api/expenses/1/
```

## Expense Categories

- FOOD
- TRAVEL
- BILLS
- SHOPPING
- OTHER

