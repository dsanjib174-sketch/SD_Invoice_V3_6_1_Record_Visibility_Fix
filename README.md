# SD Invoice V3.6.1 Record Visibility Fix

Fixed:
- Invoice section now shows all documents:
  - Tax Invoice
  - Quotation
  - Proforma Invoice
  - Delivery Challan
- Quotation and Proforma are still excluded from Ledger until converted to Tax Invoice
- Added Document Register page to view all records separately
- Ledger remains accounting-only

Replace in GitHub:
- app.py
- requirements.txt

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app
