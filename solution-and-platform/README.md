# Future-state solution and platform comparison

![Future-state process](future-state.png)

**Solution:** one cloud rental and repair record shared by all three stores. Gear marked for repair cannot be booked.

| Bottleneck today | Fix |
|---|---|
| Separate store sheets | One shared, live inventory |
| Repair status held on paper | A damaged return puts the item into downtime until a technician closes it |
| Manual availability checks | The system rejects overlapping bookings |
| Weak utilization data | Reports from one set of records |

## Platform comparison

Published list prices, checked December 6, 2026. Annual billing.

| Criteria | Booqable (Scale) | EZRentOut (Premium) | Google AppSheet (Core, custom build) |
|---|---|---|---|
| **Cost** | $149/month; extra locations $29/month each | $499/month | $10 per user per month |
| **First-year estimate** | $1,788 to $2,484 | $5,988 | $1,800 for 15 users, plus build time |
| **Fit** | Rental software with multi-location and downtime scheduling | Rental software with maintenance management and work orders | Flexible, extends Google Sheets, but booking rules must be built |
| **Scalability** | Add locations and users | Higher tiers for larger fleets | Grows per user; upkeep grows with complexity |
| **Risk** | Repair workflow is lighter than a full maintenance module | High cost; multi-location may need custom Enterprise pricing | Depends on whoever builds and maintains it |

## Recommendation: Booqable (Scale)

It covers the two failures in the data (double bookings and damaged-gear rentals) with off-the-shelf features, at less than a third of EZRentOut's price, and needs no custom build. That matters for a company with limited IT staff.

**Cloud choice:** use the vendor's hosted service. Our Lab 5 test showed we could run our own virtual machine for about $25 a month, but WOC would then have to maintain and scale it.

## Confirm during the 14-day trial

- A damaged return can immediately block the item
- How many locations the Scale plan includes
- Import of existing Google Sheets data

The AppSheet estimate assumes 15 users, which the case does not state.

## Sources

- [Booqable pricing](https://booqable.com/pricing/)
- [EZRentOut, vendor comparison page](https://ezo.io/ezrentout/blog/best-equipment-rental-software-compared/)
- [AppSheet pricing](https://about.appsheet.com/pricing)
