# Pending Complaint Follow-Up

## Problem/Feature Description

Today is April 3, 2020. A returning user wants to file a new complaint. However, the complaint bank already contains two pending complaints from previous sessions:

**Pending complaint #1:** Delta flight DL0002 AAA-EEE on January 1, 2020. Category: DELAY, Severity: MODERATE. Alex Example (Diamond Medallion). Requested 12,000 miles + meal reimbursement.

**Pending complaint #2:** Delta flight DL0004 BBB-DDD on February 1, 2020. Category: DOWNGRADE, Severity: MAJOR. Alex Example (Diamond Medallion). Requested refund of fare difference + 20,000 miles.

The user's responses when asked about pending complaints:
- For #1 (DL0002 delay): "Yeah, they gave me 6,000 miles and a $25 voucher expiring January 2021. Not great but I took it."
- For #2 (DL0004 downgrade): "Nothing. Complete silence. I'm done waiting on that one."

After resolving the pending items, the user wants help with a new complaint: Spirit Airlines flight NK0000 from Example City to Sample City on April 1, 2020, delayed 4 hours due to crew scheduling, causing a missed connection.

Assume the complaint bank has been pre-populated with the two pending complaints. Simulate running `complaints-bank.py pending` and getting the results above.

## Output Specification

Produce a file named `session-log.md` that documents:
1. How you handled each pending complaint (what resolution was recorded and why)
2. Whether any credits/vouchers from the resolutions should be logged to the travel credits inventory, and the exact commands
3. The intake for the new Spirit complaint (questions you would ask)
