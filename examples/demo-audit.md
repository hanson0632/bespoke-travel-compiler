# Demo Audit: Before vs. After (Anonymized Sample)

## Sample Input (Rough Draft)

> **User assumptions inferred:** `Pace: Fast-paced` · `Budget: Value/Budget` · `Dietary restrictions: None`
>
> - **Day 1:** Arrive City A airport at 12:30 -> Drop bags -> 14:00 timed landmark ticket -> Sunset viewpoint -> Night walk
> - **Day 2:** Checkout at 08:30 -> Move to Hotel 2 -> 08:45 timed museum entry -> afternoon train to City B -> evening transfer to City C
> - **Day 3:** Full day exploring City C

---

## Stage 2 Output: Audit & Conflict Checklist

| Risk Detected | Original Draft Issue | Rule Category | Recommended Fix |
| :--- | :--- | :--- | :--- |
| **Tight arrival buffer** | Landing at 12:30 with a 14:00 timed ticket leaves only 90 min for immigration, transit, bag drop, and travel to the venue | **Physical Feasibility** | Shift the timed entry to `16:00+` (or swap with a flexible outdoor walk) so delays do not burn a non-refundable ticket |
| **Hotel switch + early entry clash** | Checking out at 08:30 and entering a museum at 08:45 in another part of town is physically unrealistic | **Physical Feasibility** | Move the museum slot to `10:00+`, or confirm bag drop at the original hotel and transfer luggage after the visit |
| **Un-split multi-leg transfer** | "Afternoon train to City B -> evening transfer to City C" hides connection time and luggage handling | **Transfer Splitting** | Split into two explicit legs (`Leg 1: City A -> City B`, `Leg 2: City B -> City C`) and specify a station luggage storage node or buffer window |
| **Missing accommodation closure** | Does not confirm where bags and travellers sleep on Day 2 night | **Accommodation Loop** | Lock in City C hotel name and check-in window explicitly before finalizing the evening train |
| **Missing official booking details** | Generic names ("museum", "landmark") make it easy to land on marked-up reseller sites | **Booking Risk** | Populate official local venue names and direct-booking domains in Stage 3 Tracker |

---

## Why This Differs from Asking a Raw LLM

- Respects the user's **Fast-paced + Budget** choice (keeps all 3 cities instead of forcing a slow luxury schedule).
- Catches **impossible physical timings** and **hidden luggage friction** before any non-refundable tickets are booked.
- Forces **official local names & explicit split legs** so the output can be used directly at stations and booking portals.
