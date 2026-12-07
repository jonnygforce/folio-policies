# Folio Privacy Notice

Last updated: 7 December 2026

This notice describes the personal, single-user Folio installation operated by the person who connects their own financial accounts. Folio is a locally run personal-finance application, not a hosted service. It describes the current Folio implementation and does not apply to other operators' installations.

## Who operates Folio

The person who runs this installation controls it and is responsible for the information entered or imported into it. Folio has no user sign-in. By default, it listens only on the operator's Mac; changing the network binding can make it reachable to other devices on that network.

## Information Folio handles

Folio can store account names, institution names, account types, currencies, liquidity classifications, dated balances, and optional interest rates. It can also store transaction dates, descriptions, amounts, currencies, categories, transaction types, and identifiers entered manually, imported from CSV, or retrieved from a connected bank.

When Enable Banking is connected, Folio stores the connection and session identifiers, institution and account metadata, and the mapping between provider accounts and Folio accounts. A manual sync can add dated balances and up to 90 days of booked transaction activity. Bank-imported transactions are stored for review in Folio. Folio does not ask for or store bank login passwords. The Enable Banking application ID and private key are kept in local files on the operator's machine.

## How information is used and shared

Folio uses this information to display account balances and net worth, organize spending, and support the operator's personal financial planning. When the operator connects or manually syncs an account, Folio sends requests to Enable Banking to authorize access or retrieve account information; Enable Banking and the bank process those requests under their own terms and privacy notices. Folio does not initiate payments.

If the operator enables Folio's optional AI Advisor, Folio sends current account names, institutions, types, dated balances, currencies, liquidity classifications and interest rates, together with recent chat messages, to the model endpoint configured by the operator. That endpoint may be local or operated by a third party. The operator should review the endpoint provider's privacy terms before using it. Folio does not include imported transaction records in the advisor request.

## Storage and retention

Folio stores ledger and transaction records in the local PostgreSQL database configured for the installation. With the supplied Docker Compose setup, the database is kept in a local Docker volume and survives app restarts. Data remains there until the operator removes it from the database or deletes the database volume; Folio does not automatically expire ledger or transaction records.

Disconnecting a bank asks Enable Banking to close the linked session and removes Folio's local connection and account-mapping metadata. It does not remove previously imported balances or transactions from the ledger.

## Your choices and contact

The operator can stop using Folio, disconnect a bank connection, and manage or delete local data and backups. Bank consent can also be revoked through the bank or Enable Banking. Contact the Folio operator about information held in this installation, or contact the operator's bank or Enable Banking about information they hold.

**Folio data-protection contact:** [jgusitunes@gmail.com](mailto:jgusitunes@gmail.com)
