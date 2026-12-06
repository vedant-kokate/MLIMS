# MLIMS: inventory management with a barcode scanner

We built this at KJSIEIT Innovathon 2021, over 20–21 March 2021. It's an inventory system for a business that keeps stock in several warehouses. Admins manage the catalogue and stock from a web dashboard. Agents in the warehouses use a phone app to scan a product's barcode, and they can add it to stock or look up where it is and what it is.

## How it fits together

- **Web dashboard** (Django, `server/`): admins manage brands, categories, product models, warehouses, agents and individual products. Login and password reset by email use Django's built-in auth.
- **Phone app** (Flutter, `client/`): agents log in and scan a barcode with `flutter_barcode_scanner`. To **add** a product, they pick its warehouse, category, brand and model, and the app posts it to `products/add/`. To **look one up**, the app sends the scanned code to `products/fetch/` and shows the product's details: name, description, brand, MRP, image, and which warehouse it's in.

Every physical item is a `Product` with a unique barcode (`unique_identifier`). It points to a `ProductModel` (the catalogue entry, with its MRP and image), a `Brand`, a `Category` and the `WareHouse` holding it. The `Order`, `OrderItem` and `Customer` models let a sale be recorded against an agent.

## Team

| | |
| --- | --- |
| [@mishrakeshav](https://github.com/mishrakeshav), [@mohilkhare1708](https://github.com/mohilkhare1708) | Django server and web dashboard |
| [@Phoenix009](https://github.com/Phoenix009) | Flutter app |
| [@vedant-kokate](https://github.com/vedant-kokate) | Flutter product details screen: the card that shows a scanned product's details from `products/fetch/` |

This is my fork. The original repo is [mohilkhare1708/MLIMS](https://github.com/mohilkhare1708/MLIMS).

## Running it

```sh
cd server
pip install -r requirements.txt
python manage.py migrate && python manage.py runserver 0.0.0.0:8000

cd ../client
flutter pub get && flutter run      # point the API host in lib/services/api.dart at your server
```

To send password-reset emails, set `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` in the environment. Set `DJANGO_SECRET_KEY` too, for anything beyond local use.

The code dates from March 2021 (Flutter before null safety), so it needs the Flutter and Django versions of that time to run unchanged.
