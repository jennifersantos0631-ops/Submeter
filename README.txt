SUBMETER Billing System

Upload all files in this folder to the ROOT of your GitHub repository and enable GitHub Pages (main / root).

Features in this starter:
- Monthly Meralco bill, total kWh, reference rate
- Unlimited consumer records with editable rates and readings
- Automatic kWh and consumer bill calculations
- Meter photo and notes per consumer
- Partial/full consumer payments
- Separate owner balance and owner payments
- Payment history and JSON export/import
- PWA install support

Important calculation:
Owner allocation = max(0, actual Meralco bill - sum of consumer bills).
Consumer bill = max(0, current reading - previous reading) * consumer rate.

Data is stored locally in the browser/device. Export backups regularly. JSON backup currently does not include consumer photos. The six-month retention policy is not enforced automatically in this starter; history is retained until deleted or browser data is cleared. This is a PWA starter, not an APK. Background notifications are not implemented.
