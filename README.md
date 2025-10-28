## Disney Drinks Project – Public APIs, Functions, and Components

This project is a simple web application to register customers, create drink orders, and view order history and customer status.

- Tech: PHP 8, MySQL/MariaDB, HTML, CSS, Bootstrap 4
- Database: `drinksproject` (see `drinksproject.sql`)
- Server assumptions: running on `localhost` with PHP + MySQL. Default DB user in code is `root` with empty password.

### Quick start
- Import `drinksproject.sql` into your MySQL/MariaDB instance to create `customers` and `orders` tables and seed sample data.
- Ensure your MySQL connection matches credentials in the PHP scripts (host `localhost`, user `root`, password empty by default).
- Serve the app (for example):
  - PHP built-in server: `php -S localhost:8000` (then visit `http://localhost:8000/index.php`)
  - Or via Apache/XAMPP by placing files in your webroot.

---

## Public endpoints (HTTP APIs)

All endpoints return HTML pages (not JSON). Parameters are form fields (application/x-www-form-urlencoded).

### 1) Home
- Route: `GET /index.php`
- Purpose: Landing page and navigation.
- Params: none

### 2) Register user (form)
- Route: `GET /register.php`
- Purpose: Displays a form to register a new customer.
- Params: none

### 3) Register user (submit)
- Route: `POST /register_submit.php`
- Purpose: Creates a new customer row and displays the assigned customer ID.
- Request fields:
  - `email` (string, required)
  - `firstname` (string, required)
  - `lastname` (string, required)
- Response: HTML page with success message and the new customer `ID`, or error text.
- Example:
```bash
curl -X POST http://localhost/register_submit.php \
  -d "email=alice@example.com" \
  -d "firstname=Alice" \
  -d "lastname=Wonder"
```

### 4) Create order (form)
- Route: `GET /createorder.php`
- Purpose: Displays an order form and computes total price client-side.
- Params: none

### 5) Create order (submit)
- Route: `POST /createorder_submit.php`
- Purpose: Persists a new order for an existing customer and shows the running total and order history table.
- Request fields:
  - `id` (integer, required) – customer ID; must already exist
  - `size` (enum, required) – one of `S`, `M`, `L`
  - `drinktype` (enum, required) – one of `soda`, `tea`, `fruit punch`
  - `quantity` (integer, required) – number of drinks
  - `totalPrice` (decimal as string, required) – total cost computed client-side
- Response: HTML page with confirmation, updated total amount spent for the customer, and a table of their orders. If the customer ID does not exist, an error message is shown.
- Examples:
  - Without graphics, `M` (16 oz) tea at $0.25/oz, quantity 2 ⇒ totalPrice = 0.25×16×2 = `8.00`
```bash
curl -X POST http://localhost/createorder_submit.php \
  -d "id=1" \
  -d "size=M" \
  -d "drinktype=tea" \
  -d "quantity=2" \
  -d "totalPrice=8.00"
```

### 6) View orders
- Route: `GET|POST /vieworders.php` (self-submitting form)
- Purpose: Shows customer details, loyalty status, and a table of orders for a given customer ID.
- Request fields (POST):
  - `customer_id` (integer, required)
  - `submit` (any value) – presence triggers processing
- Response: HTML page with customer info, computed status (`Regular`, `Gold`, `Platinum`), and order table.
- Status thresholds: `Regular` if total spent < $50; `Gold` if $50 ≤ total < $200; `Platinum` if total ≥ $200.
- Example:
```bash
curl -X POST http://localhost/vieworders.php \
  -d "customer_id=1" -d "submit=Submit"
```

---

## Client-side functions

### `calculateTotalPrice()`
- Defined in: `createorder.php`
- Trigger: `onsubmit` handler of the order form (`id="myForm"`)
- Reads:
  - Selected drink type price per oz from `<option data-price>`
  - Selected size ounces from `<option data-ounces>`
  - Graphics surcharge (if "Yes") from `data-price-small|medium|large` on the `#yes` radio
  - `quantity` input
- Writes:
  - Sets hidden input `#totalPrice` to a fixed-2 decimal string
- Returns: `boolean` – shows a confirm dialog with the computed total and submits if confirmed
- Formula: `totalPrice = (basePricePerOz × ounces + graphicsSurcharge) × quantity`

---

## Server-side components

### Layout
- `header.php`: HTML `<head>`, Bootstrap CSS, top navigation bar with links to Home, Create Order, View Orders, Register.
- `footer.php`: Footer markup and Bootstrap JS includes.

### Pages
- `index.php`: Includes `header.php`/`footer.php`, displays a welcome message.
- `register.php`: Registration form posting to `register_submit.php`.
- `createorder.php`: Order form with client-side price calculation.
- `vieworders.php`: Form to view a customer's orders and status.

### Styles
- `stylesheet.css`: Base layout styles and a simple table theme.
  - Key selectors: `nav`, `footer`, `.container`, `table`, `th`, `td`, `tr:nth-child(even)`

---

## Database schema (reference)

See `drinksproject.sql` for full DDL and seed data. Summary:

- Table `customers`
  - Columns: `ID` (PK, AUTO_INCREMENT), `Email`, `First_Name`, `Last_Name`, `Amount_Spent` (DECIMAL), `Discount` (INT), `Bonus_Bucks` (DECIMAL)
- Table `orders`
  - Columns: `ID` (customer ID), `Size` (`S|M|L`), `Drink_Type` (`soda|tea|fruit punch`), `Quantity` (INT), `Total_Price` (DECIMAL)
- Relationship: `orders.ID` references `customers.ID` (no FK constraint defined in SQL dump).

Notes:
- Column names are used case-insensitively by MySQL in this project.
- The app updates `customers.Amount_Spent` from the sum of matching `orders.Total_Price` for each submit.

---

## Usage flows

1) Register a user
- Visit `register.php`, submit email, first name, last name. Copy the displayed customer ID.

2) Create an order
- Visit `createorder.php`, enter the customer ID, select drink type and size, choose quantity, optionally enable graphics, then submit after confirming the total.

3) View orders and status
- Visit `vieworders.php`, enter the customer ID, submit to see order history and loyalty status.

---

## Operational considerations
- This demo uses raw string interpolation in SQL. For production, use prepared statements and input validation.
- The `totalPrice` is computed client-side and trusted by the server; for production, recompute on the server.
- Refreshing the confirmation page after order submission may resubmit the order (as noted on the page).

