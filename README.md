[Apify Vehicle Lookup](https://apify.com/car_map/apify-vehicle-lookup?fpr=data)

# UK Vehicle Information Lookup

Look up comprehensive vehicle data for any UK registration number. Get tax status, MOT information, specifications, and more in seconds.

## What You'll Get

- **Tax Status** - Current status and due date
- **MOT Information** - Status and expiry date
- **Vehicle Details** - Make, year, fuel type, colour
- **Specifications** - Engine capacity, CO2 emissions
- **Registration Info** - First registration date, V5C issued date
- **Export Status** - Whether marked for export

## Perfect For

**Vehicle Traders** - Verify details before purchase or sale

**Fleet Managers** - Monitor tax and MOT compliance across your fleet

**Insurance Providers** - Validate vehicle information for quotes

**Automotive Services** - Quick lookups for accurate records

**Developers** - Integrate UK vehicle data into your applications

## How It Works

Simply enter UK vehicle registration numbers:

```
{
  "registrations": ["AB12CDE", "XY99ZXY"]
}
```

You can look up **1 to 50 vehicles per run**.

## What You'll See

Results include complete vehicle information in an easy-to-read format:

```
{
  "registrationNumber": "AB12CDE",
		"taxStatus": "Taxed",
		"taxDueDate": "2025-12-01",
		"motStatus": "Valid",
		"make": "VAUXHALL",
		"yearOfManufacture": 2017,
		"engineCapacity": 1399,
		"co2Emissions": 128,
		"fuelType": "PETROL",
		"markedForExport": false,
		"colour": "WHITE",
		"typeApproval": "M1",
		"dateOfLastV5CIssued": "2025-04-25",
		"motExpiryDate": "2026-06-11",
		"wheelplan": "2 AXLE RIGID BODY",
		"monthOfFirstRegistration": "2017-06"
}
```

Multiple views available:

- **Overview** - Quick summary of all lookups
- **Errors Only** - See only failed lookups
- **Full Details** - Complete data for all vehicles

## Pricing

**Pay only for what you use:**

- Small fee per run
- Per-vehicle lookup charge
- Set spending limits to stay in control

## Export Options

Download results in your preferred format:

- JSON
- CSV
- Excel
- HTML

## Getting Started

1. Enter vehicle registration numbers
2. Run and get results in seconds
3. Export your data

## Key Benefits

✅ Official UK vehicle data
✅ Bulk lookups (up to 50 vehicles)
✅ Fast, reliable results
✅ Multiple export formats
✅ Simple pay-per-use pricing

---

**Ready to start?** Enter your vehicle registrations and get instant results.