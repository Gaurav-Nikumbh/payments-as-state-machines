# payments-as-state-machines
"Payments are not about moving money.
They are about deciding when money should not move."

Modern payment systems are not simple success or failure APIs.

Behind every payment lies a sequence of state transitions that determine when money can safely move, when it should wait, when it should fail, and when human intervention becomes necessary.

This repository explores how modern payment platforms use state machines to improve:

Reliability
Recovery
Customer trust
Reconciliation
Fraud prevention
Operational visibility
Why This Repository Exists

Most people think payments work like this:

Customer → Payment → Success

Reality is very different.

Intent
↓
Validation
↓
Risk Evaluation
↓
Queue
↓
Dispatch
↓
Settlement
↓
Reconciliation

Every transition represents a product decision.

Should we retry?

Should we block?

Should the customer wait?

Should operations intervene?

Understanding these states is critical for building reliable financial products.

Why Payment States Matter

Payment states help platforms:

✅ Prevent duplicate transactions

✅ Recover from failures

✅ Support reconciliation

✅ Improve customer communication

✅ Reduce operational risk

✅ Enable safe retries

Without state management, payment systems become difficult to operate, troubleshoot, and trust.

Core Payment States
State	Purpose
Pending	Payment intent captured
Validating	Balance, limits, and risk checks
Queued	Waiting for processing window
Dispatched	Instruction sent to processor
Settled	Funds successfully moved
Returned	Payment rejected after processing
Failed	Payment blocked or declined
Requires Review	Exception requiring manual action
Standard Payment Flow
Customer Initiates Payment
            ↓
         Pending
            ↓
       Validation
            ↓
      Risk Evaluation
            ↓
         Queued
            ↓
       Dispatched
            ↓
        Settled

Alternative paths:

Validation → Failed

Dispatched → Returned

Dispatched → Requires Review
Payments Are Asynchronous

Most payment systems do not process transactions instantly.

External processors, clearing networks, risk systems, and settlement windows introduce delays.

This means:

Success may arrive later.
Failures may arrive later.
Returns may occur days later.
Settlement may happen separately.

Payment platforms must therefore manage state transitions rather than simple API responses.

Product Decisions Enabled by States

State machines support important product decisions:

Retry Eligibility

Can the transaction safely retry?

Customer Messaging

What should the user see?

Operational Escalation

When should support intervene?

Fraud Review

Should the payment be held?

Reconciliation

Has the transaction actually settled?

Risk Management

Should funds move immediately?

Common Failure Scenarios
Scenario	State
Insufficient funds	Failed
Risk violation	Failed
Processor timeout	Requires Review
Network outage	Queued
ACH return	Returned
Duplicate request	Ignored through idempotency
Reliability Patterns

Modern payment systems rely on:

Idempotency
Retry policies
Exponential backoff
Circuit breakers
Dead-letter queues
Event-driven processing

These patterns prioritize ledger accuracy over execution speed.

What Product Managers Should Understand

Payment states influence:

Customer trust
Fraud prevention
Reliability
Support operations
Reconciliation
Risk management

Product managers who understand state transitions can make better decisions around:

Retries
Failures
Customer communication
Operational workflows
Recovery strategies
Common Mistakes

❌ Treating payments as success or failure.

❌ Retrying every failed transaction.

❌ Exposing internal states to customers.

❌ Ignoring reconciliation.

❌ Optimizing approval rates without considering risk.

❌ Assuming payment completion equals settlement.

Key Takeaway

A payment is not a single transaction.

It is a series of state transitions that determine when money can safely move.

The quality of those transitions directly impacts:

Reliability
Customer trust
Fraud exposure
Operational efficiency
Financial accuracy
Related Topics
Payment Orchestration
Retry Decision Systems
Fraud & Risk Controls
Reconciliation
Event-Driven Systems
Financial Infrastructure

"Payments are not about moving money.

They are about deciding when money should not move."
