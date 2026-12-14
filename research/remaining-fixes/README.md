# Remaining EPrints research

## Duplicate ID retrieval

Status: Experimental correction.

Database::get_dataobjs uses a lookup that maps each ID
to its last input position, potentially dropping duplicates.

The proposed correction restores duplicate records in their
original positions using independent copies of their metadata.

Validation:
- MariaDB 10.11: 20/20 retrieval assertions passed.
- MySQL 8.4: 20/20 retrieval assertions passed.
- Metadata independence: 50/50 assertions per engine.
- No additional SQL queries in the measured workloads.

The intended duplicate-ID behavior requires upstream confirmation.
Duplicate-heavy workloads take longer because the corrected
implementation returns all requested records.

## Unicode insertion handling

Status: Unresolved.

Direct internal LIST cache insertion with certain unflagged
Perl strings can produce database encoding errors.

The original implementation may continue after a failed insert.
The batched implementation explicitly checks execution failure.

This improves error handling but does not resolve the underlying
encoding problem.

Normal application-level exposure remains unconfirmed.

## Publication status

These findings are preserved for future investigation.
They are not part of the current performance contribution.
