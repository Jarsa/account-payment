You can use payment distribution suggestion, and if system found moves
pending to reconcile related with partner selected, system will create
all lines trying to pay all invoices until amount remain

You can add manually lines, if payment don't detect lines specified,
payment works as a normal payment

With the full accounting features (e.g. the Enterprise `accountant` module),
payment methods usually have no outstanding account, so a regular payment
creates no journal entry until it is matched with a bank statement line.
A payment with counterpart lines needs its journal entry to reconcile those
lines when it is confirmed, so it is posted against the outstanding
receipts/payments account of the company's chart of accounts (or its
internal transfer account) instead. Both behaviours can coexist
in the same journal.
