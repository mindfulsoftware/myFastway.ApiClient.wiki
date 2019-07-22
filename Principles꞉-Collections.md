## Summary

When consigning, a collection object is automatically added to your consignment if its not provided.

```json
{
  "pickupDetails": {
      "preferredPickupDate": "yyyy-MM-ddTHH:mm:ss",
      "preferredPickupCycleId" : 0
  }
}
```

**preferredPickupDate** - This is the preferred collection date, defaulting to todays date

**preferredPickupCycleId** - This is the preferred collection cylce, defaulting to NextCycle
