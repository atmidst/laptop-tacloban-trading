# Laptop Tacloban Trading

Website: https://atmidst.github.io/laptop-tacloban-trading/

## Update your laptops

All laptops are in the file **laptops.json**. Open it, click the pencil icon, change it, then click **Commit changes**. The website updates in about 2 minutes.

**Mark a laptop as sold:** change `"sold": false` to `"sold": true`.

**Change a price:** edit the number after `"price":`. Use numbers only, like `23500`.

**Add a new laptop**
1. Upload its photos with **Add file > Upload files**. Square photos look best. Use simple names, like `photo-hp15.jpg`.
2. In laptops.json, paste this right after the first `[`, then edit it:

```json
  {
    "id": "hp-15",
    "name": "HP 15",
    "sold": false,
    "price": 20000,
    "uses": ["School and work"],
    "specs": {"Processor": "Intel Core i5", "Graphics": "Intel (built in)", "Memory": "8GB", "Storage": "512GB SSD", "Display": "15.6 inches", "Battery": "85% health", "Condition": "Light scratches"},
    "note": "Good for school and office work.",
    "photos": ["photo-hp15.jpg"]
  },
```

Keep the quotes and commas as they are. If there is a typo, the website keeps showing the older list, so nothing breaks.

Before uploading a photo, check that it does not show a serial number, Device ID, Product ID or QR code.
