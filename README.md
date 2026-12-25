**The answers are on the `Assignment` branch.** `main` holds the project scaffolding only;
the pull request from `Assignment` into `Dev` is where the review happens.

# Bank Management System — Database 01 (ERD)

## Source

`Bank Management System.docx` in the course Drive, Database 01 > Session 01 [ERD] > Data > Task.

## Business rules captured

1. A new account is only created when the branch exists and every linked customer is already registered.
2. A joint account records every owner in AccountOwnership, with the ownership type (primary or co-holder).
3. Every transaction adjusts CurrentBalance: deposits increase it, withdrawals and payments decrease it.
4. Managers monitor every account under their own branch and the accuracy of its transactions.

The National Bank Group operates several branches across the country. This repository holds the
database design for the system described in the Database 01 sheet: the requirement text, the
entities and their attributes, and the entity-relationship diagram. There is no code in this
assignment; the deliverable is the design.

## Requirement (from the sheet)

Each branch has its own name, unique branch code, address, contact phone number, and manager who
oversees daily operations. A branch can manage many accounts, but each account must belong to one
branch only. The bank serves both individuals and businesses.

Each branch has one manager, who oversees daily operations. Every manager has a unique
identification, along with personal details such as full name, email address, phone number, and
hire date.

Customers usually visit the nearest branch to open and manage their accounts, though they may use
services from any branch once registered in the system. Every customer has a unique identification
number, along with personal details such as full name, date of birth, national ID, email address,
phone number, and home address. Some customers are individuals, while others represent businesses
or organizations.

Customers can open one or more bank accounts, and sometimes two or more customers share the same
account (such as a joint savings account between business partners). Each account is identified by
a unique account number. The system also records the account type (savings, current, business),
opening date, current balance, and the branch where the account was first created.

When customers are linked to accounts, the bank keeps track of the relationship between customers
and accounts: the date ownership starts, the ownership type (primary holder or co-holder), and
whether the account is active or closed.

For transparency and financial tracking, the bank stores all transactions related to each account.
A transaction includes a transaction number, transaction date, amount, transaction type (deposit,
withdrawal, transfer, payment), and a short description of the purpose. Each transaction must be
tied to the specific account it affects. The system maintains a complete transaction history so
account statements can be generated at any time.

Whenever a new account is created, the system verifies that the branch exists and that the
customer(s) linked to the account are already registered. If two customers open a joint account,
both appear in the system as account owners. When a transaction occurs, it adjusts the account
balance by the transaction type: deposits increase the balance, withdrawals and payments decrease
it. Managers at each branch monitor all accounts under their branch and the accuracy of recorded
transactions. A single customer may hold accounts across different branches, and customer data must
stay accurate and consistent across all branches.

## Entities

| Entity | Key | Attributes |
| --- | --- | --- |
| Manager | ManagerID | FullName, Email, Phone, HireDate |
| Branch | BranchCode | Name, Address, Phone, ManagerID (FK, one manager per branch) |
| Customer | CustomerID | FullName, DateOfBirth, NationalID, Email, Phone, HomeAddress, CustomerType (Individual / Business), OrganizationName |
| Account | AccountNumber | AccountType, OpeningDate, CurrentBalance, BranchCode (FK), Status |
| AccountOwnership | AccountNumber + CustomerID | OwnershipStartDate, OwnershipType (Primary / Co-holder), IsActive |
| Transaction | TransactionNumber | TransactionDate, Amount, TransactionType (Deposit / Withdrawal / Transfer / Payment), Description, AccountNumber (FK) |

## Relationships

- A **Branch** has exactly one **Manager**; one manager runs one branch (1:1).
- A **Branch** manages many **Accounts**; each account belongs to exactly one branch (1:N).
- A **Customer** can hold many accounts, and an account can have several customers (M:N), resolved
  by **AccountOwnership**, which also carries the ownership dates, ownership type and active flag.
- An **Account** has many **Transactions**; each transaction belongs to exactly one account (1:N).
- A customer's accounts may sit in different branches; nothing ties a customer to a single branch,
  which is why the branch link lives on the account, not on the customer.

## ERD

```mermaid
erDiagram
    MANAGER ||--|| BRANCH : "manages"
    BRANCH ||--o{ ACCOUNT : "holds"
    CUSTOMER ||--o{ ACCOUNT_OWNERSHIP : "owns"
    ACCOUNT ||--o{ ACCOUNT_OWNERSHIP : "has holders"
    ACCOUNT ||--o{ TRANSACTION : "records"

    MANAGER {
        int ManagerID PK
        string FullName
        string Email
        string Phone
        date HireDate
    }
    BRANCH {
        string BranchCode PK
        string Name
        string Address
        string Phone
        int ManagerID FK
    }
    CUSTOMER {
        int CustomerID PK
        string FullName
        date DateOfBirth
        string NationalID
        string Email
        string Phone
        string HomeAddress
        string CustomerType
        string OrganizationName
    }
    ACCOUNT {
        string AccountNumber PK
        string AccountType
        date OpeningDate
        decimal CurrentBalance
        string BranchCode FK
        string Status
    }
    ACCOUNT_OWNERSHIP {
        string AccountNumber PK, FK
        int CustomerID PK, FK
        date OwnershipStartDate
        string OwnershipType
        bool IsActive
    }
    TRANSACTION {
        int TransactionNumber PK
        datetime TransactionDate
        decimal Amount
        string TransactionType
        string Description
        string AccountNumber FK
    }
```

## Design notes

- **AccountOwnership is an entity, not a link table.** The sheet asks for the date ownership
  started, the ownership type and whether the account is active, so the relationship itself carries
  data and needs its own composite key.
- **Balance is stored on Account and updated by transactions.** The sheet says a transaction adjusts
  the balance; keeping the running balance on the account is what makes statements cheap to produce,
  while the transaction rows remain the history of how it got there.
- **The manager link sits on Branch.** "Each branch has one manager" is 1:1, so the foreign key goes
  on the branch side.
- **A branch check happens before an account is created.** That is an application rule; the design
  supports it because BranchCode is a required foreign key on Account.
