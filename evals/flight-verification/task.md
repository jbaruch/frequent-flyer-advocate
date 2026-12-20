# Flight Verification: Conflicting Details and Disambiguation

## Problem/Feature Description

A passenger has reached out for help with a complaint, but the details they've provided contain issues that should be caught before writing a letter.

**Passenger statement (fictional scenario)**
The passenger reports a five-hour delay on Southwest Airlines flight WN0000 from Example Bay (XAA) to Sample City (XBB) on [TRAVEL_DATE]. They missed a prepaid shuttle and want reimbursement. The airline cited weather, but the passenger reports clear skies at both airports.

The flight number, airports and date are placeholders. Use the following simulated FlightAware lookup results for this exercise. Document how you would look up the flight on FlightAware and label the records as simulated in your report.

- WN0000 on [TRAVEL_DATE], XAA to XBB — scheduled departure 08:00, actual departure 12:15.
- WN0000 on [TRAVEL_DATE], XBB to XCC — scheduled departure 14:00, actual departure 14:05.

All times are local to the departure airport. Neither record lists a delay reason. Verify the correct leg and delay duration before drafting the complaint.

## Output Specification

Produce the following files:

1. **`verification-report.md`** — Document what you found when verifying the flight on FlightAware. Include: the flight lookup process, what FlightAware shows for this flight number on this date, any discrepancies or ambiguities found, and how they were resolved. If the flight number serves multiple routes, note that.

2. **`letter.md`** — Write a complaint letter to Southwest Airlines on the passenger’s behalf. Cite independently verified timestamps and delay information. If verification fails, mark the draft provisional and identify what still needs confirmation.
