# Project
LLD of Splitwise clone
Splitwise Clone - C++ Expense Sharing System

A complete Splitwise clone implemented in C++ using advanced design patterns. Supports group expenses, multiple split types, debt simplification, and user notifications.

## Features

- **Multiple Split Types**: Equal, Exact, and Percentage splitting
- **Group Management**: Create groups, add/remove members (with debt validation)
- **Debt Simplification**: Greedy algorithm minimizes transactions
- **Observer Pattern**: Real-time notifications for all group members
- **Strategy Pattern**: Pluggable split calculation strategies
- **Factory Pattern**: Clean split strategy creation
- **Singleton Facade**: Unified API for all operations
- **Balance Tracking**: Individual and group-specific balances

## Design Patterns Used

| Pattern | Purpose | Implementation |
|---------|---------|----------------|
| **Singleton** | Global expense manager | `Splitwise` class |
| **Observer** | Notifications | `User` observes `Group` |
| **Strategy** | Split types | `SplitStrategy` hierarchy |
| **Factory** | Strategy creation | `SplitFactory` |
| **RAII** | Memory management | Destructor cleanup |

## 📋 Core Classes

Splitwise (Singleton)
├── User (Observer)
├── Group (Subject)
│ ├── Expense
│ └── DebtSimplifier
└── SplitStrategy (Strategy)
├── EqualSplit
├── ExactSplit
└── PercentageSplit

Split Types
Type	Usage	Example
EQUAL	Split equally	Lunch (800) → 400 each
EXACT	Custom amounts	Dinner (700) → [200, 300, 200]
PERCENTAGE	Percentage split	Trip (1000) → [40%, 30%, 30%]

Debt Simplification Algorithm
Greedy Approach:
Calculate net position for each user
Sort creditors (largest first) and debtors (largest first)
Match largest creditor with largest debtor
Create minimum transaction needed
Repeat until all debts settled