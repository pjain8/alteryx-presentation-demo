# Problem statement

_Approved by Preeti, Dec 6, 2026._

We're a company that checks health insurance claims for mistakes. To win a new client, we have to prove we'll save them money. For the data engineer, that comes down to two problems.

## Problem 1: Make their data usable

During the sales process, the client hands us a big pile of old claims, often two years' worth. It's messy. Columns are named differently, formats don't match, and important details are missing, like which procedure was done or which doctor did it.

Our claim-checking system can't read data like that. That system looks at each claim and says, for example, "deny this one, because the policy only allows this procedure once a year."

So first, we have to clean the data, fill in the gaps from other sources, and reshape it into the format our system understands. The client won't send everything at once, so this has to work every time a new file shows up, not just once.

## Problem 2: Show them savings they'll believe

Once our system has checked every claim, we have a decision for each one. But we can't just hand the client a giant table and say "figure out how much we saved you."

They already pay another company to check their claims, and the data they sent shows what was actually paid after that company's checks. So we compare what they paid with what we would have paid. The difference is the **extra savings** we bring.

We turn that into clear numbers: how much, on which kinds of claims, and from which providers. That shows the client why switching to us is worth it.

## Why it matters

If we can't do both, we don't sign the client.

## Background facts (from Preeti)

- The client's data is **post-pay**: claims that were already paid or denied, after the current vendor's checks.
- We convert it to a **prepay** shape ("not yet decided") so our checks can run as if the claims were new.
- **Extra (incremental) savings** = what we would deny or reduce, compared with what was actually paid.
- The client won't send more data until we prove savings, and files arrive in batches.
