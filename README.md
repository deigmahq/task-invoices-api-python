# Invoices API

The invoice listing behind the accounts screen, and the month-end statements the accounts team
sends out.

## Customers report missing invoices from page 3 onward

Support ticket #4821. A customer with 45 invoices opens the list at 10 per page, newest first.
Pages 1 and 2 are right. Page 3 starts at INV-0015, so INV-0016 to INV-0025 are not on any page.
Other accounts with more than two pages see the same kind of gap.

Expected: every invoice is on exactly one page.

## What to send back

About 30-45 minutes. Open a pull request on your copy of this repository, as you would at work, with
a short description of what you changed and anything you noticed along the way.

## Running it

Python 3.10 or newer: `python3 --version` says which you have (the one in Apple's Command Line Tools,
and Debian 11's, is 3.9: too old). From the repository root:

```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pytest
```

On Debian or Ubuntu, if the first command says `ensurepip` is not available, run
`sudo apt install python3-venv` and try again.

The listing is `app.invoices.list_invoices`; the statements are built in `billing/export.py`.
