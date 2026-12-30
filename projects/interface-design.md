[Everett De Bree](https://github.com/end613) / CS 319

# Two interface design projects

I worked on two different ways to make status clear on a small screen. In one, a family needs to know who is responding to an alert. In the other, a borrower needs to distinguish a scheduled payment from a recorded one.

## Family Safety

**Design question** — If a relative agrees to check on someone, what should the rest of the family see?

I used simulated interviews to identify three things a relative needs at a glance. What triggered the alert? When did it happen? Has anyone agreed to respond?

| Screen | Decision |
| --- | --- |
| Alerts | Show who the alert concerns and when it happened. Keep a path to the details. |
| Stove alert | Offer a call, a way to volunteer to check, and a way to ask another relative. |
| Walking alert | Separate distance from home from the person’s daily activity. Show when the sensor last reported. |
| Family check-in | Show who accepted responsibility while keeping the incident open until someone confirms the outcome. |

I treated **“I’ll check”** as a commitment to act. Marking the incident resolved at that point could lead another relative to assume someone had already checked.

## LoanLink

**Design question** — How can a borrower using a keypad phone tell what is due and what has already been paid?

I designed two wireframes for a borrower with an active loan. The home screen puts the next payment, currency and due date above a numbered menu. The borrower can select **Repayments** with the keypad and return without losing their place.

| Home | Repayments |
| --- | --- |
| Next amount and due date | Next scheduled payment |
| Remaining balance and loan status | Last recorded payment and receipt status |
| Last update time | Navigation back to the loan overview |

The two labels make it possible to check a past payment and plan for the next one without confusing the dates.

*These projects are interface designs and wireframes.*
