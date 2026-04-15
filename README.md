# Add Business Hours

**Professor Flow | Salesforce Flow Invocable Action**

Adds an interval of time from a start DateTime, traversing business hours only. Returns the result DateTime in the local time zone.

## What It Does

This invocable action wraps Salesforce's native `BusinessHours.add()` method and exposes it to Flow. Pass in a start date, a Business Hours ID, and a duration in milliseconds — it returns the future DateTime counting only working hours.

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Start Date | DateTime | Yes | The starting date and time |
| Business Hours Id | String | Yes | ID of the Business Hours record (from Setup) |
| Interval To Add (Milliseconds) | Long | Yes | Time to add in milliseconds |

## Output

| Parameter | Type | Description |
|-----------|------|-------------|
| Next Business Date | DateTime | The calculated future DateTime |

## Common Intervals

| Duration | Milliseconds |
|----------|-------------|
| 1 hour | 3,600,000 |
| 4 hours | 14,400,000 |
| 8 hours (1 business day) | 28,800,000 |

## Installation

Deploy to your Salesforce org using SFDX:

```bash
sf project deploy start --source-dir force-app
```

Or deploy via VS Code, Change Sets, or your preferred deployment tool.

## Files

```
force-app/main/default/classes/
├── addBusinessHours.cls           # Invocable action
├── addBusinessHours.cls-meta.xml  # Metadata
├── addBusinessHoursTest.cls       # Test class
└── addBusinessHoursTest.cls-meta.xml
```

## Documentation

Full documentation at [professorflow.com/components/add-business-hours](https://professorflow.com/components/add-business-hours)

## License

MIT
