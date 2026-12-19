# Pachinkuy

| Field | Details |
| :--- | :--- |
| **Event** | THE ACE CTF 2026 |
| **Category** | Web Exploitation |
| **Vulnerability** | Self-Transfer, Missing Fund Reservation, Race Condition (CWE-362, CWE-457) |
| **Tools** | Python, requests, threads |

## Overview
A Laravel wallet/game app with a separate money service allows transferring funds to yourself and does not reserve the balance while a transfer is pending. Combined with non-atomic balance updates in the money service, many pending transfers can be created from the same balance and executed in parallel, growing the balance indefinitely until the flag can be bought.

## Reconnaissance & Analysis
Two URLs (main and mirror) and a source ZIP are provided:

![Challenge attachment](./assets/01.png)

The first vulnerability is in `pachinkuy/routes/api.php`:

![routes/api.php](./assets/02.png)

That route leads to `pachinkuy/app/Http/Controllers/TransferController.php`:

![TransferController.php](./assets/03.png)

There is no comparison between sender and receiver: as long as the submitted value matches either, the transfer is accepted. So a self-transfer is considered valid:

![No self-transfer validation](./assets/04.png)

The second vulnerability is in `pachinkuy/app/Services/TransferService.php`. Once the wallet is found, the code only checks the source account balance:

![TransferService.php](./assets/05.png)

A pending transfer is then created. At the inquiry stage the balance is not reduced, not reserved, there is no row lock on the account, no limit on pending transfers from the same balance, and no validation that source and target differ. As a result, many pending transfers can be created against the same balance.

The third vulnerability is in the money service, `money-service/app/Http/Controllers/TransferController.php`:

![money-service TransferController](./assets/06.png)

A pending transfer reduces the source and credits the beneficiary. Different accounts follow the normal flow; the same account transfers to itself. The update uses values from already-loaded Eloquent objects/relations, not atomic operations like `increment()`/`decrement()` with a row lock. A second operation can therefore read a stale balance: the race condition.

## Vulnerability Root Cause

1. **Self-transfer allowed**: no `source != target` validation, so sending to yourself is valid.
2. **Balance not reserved while pending**: inquiry only checks the balance without locking or deducting it, so one balance can back many pending transfers.
3. **Non-atomic balance updates**: the money service uses already-loaded object values (not `increment()`/`decrement()` plus row locks), so parallel executions read stale balances and the final balance grows instead of shrinking.

## Exploitation

System flow: registration creates a main wallet with 10,000. Users create game wallets (slot, roulette, pachinko) and move funds from main via the switch wallet feature. Transfers are two-stage: inquiry (checks wallets, balance, daily limit; creates a pending transfer + `reference_no`), then execute (send `reference_no` to the money service).

To buy the flag, checkout creates a bill paid from the main wallet. After payment, the inventory item is marked paid and the product detail endpoint shows the flag. The flag can only be paid from the main wallet, while game winnings sit in game wallets, so funds must be moved back to main first.

Solver:
1. Register + login, get 10,000.
2. Check the flag price; set `target` slightly above it.
3. Since self-transfer is valid, send main -> main.
4. Create 25 pending transfers per burst, 3 rounds with a 65-second pause between bursts (rate limit).
5. After 3 rounds the balance suffices; buy the flag.

![Solver and result](./assets/07.png)

References:
- https://chatgpt.com/share/6a4f12a0-b67c-83ec-87a8-f4435c4ffa6d

## Remediation

- **Reject self-transfers**: explicitly validate `source != target` in both controller and service.
- **Reserve funds at inquiry**: deduct or lock the balance (row lock / `SELECT ... FOR UPDATE`) when creating a pending transfer, and cap pending transfers per account.
- **Atomic updates**: use `increment()`/`decrement()` or conditional queries (`WHERE balance >= amount`) inside proper database transactions.
- **Idempotency and rate limiting**: make `reference_no` single-use and throttle transfer execution per account.

## Flag

```text
ACE{ecf2d46b6176cb7afa07452cccd92a55ce4fa8b2}
```
