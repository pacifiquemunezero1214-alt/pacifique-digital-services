PACIFIQUE DIGITAL SERVICES - MARKETPLACE FEATURE UPDATE

This update adds a sale/rent Marketplace with admin listing approval, seller inquiries, favorites, seller-confirmed transaction records, 3% commission tracking, and image validation/resizing to WEBP stored in the database.

INSTALL
1. Stop the Flask server.
2. Back up app.py, requirements.txt, templates/, and static/css/style.css.
3. Extract this ZIP into the project root E:\PacifiqueDigitalServices and allow files to merge/overwrite.
4. Run: python -m pip install -r requirements.txt
5. Run: python -m py_compile app.py
6. Start Flask locally and test /marketplace and /manager/marketplace before deployment.

NOTES
- Existing service request/payment models and routes are not modified.
- New Marketplace tables are created by the existing db.create_all() startup call.
- Listings default to Pending and require manager approval.
- Seller confirms a transaction from an inquiry; system calculates 3% commission as Due. Admin marks it Paid only after actual receipt. Buyer payment is direct to seller and cannot be verified automatically.
- Images are limited to JPG/PNG/WEBP and 8 MB before optimization.
- This feature was syntax/Jinja checked; full live database/browser testing must be done locally before deployment.
