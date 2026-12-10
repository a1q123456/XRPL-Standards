<pre>
  xls: 66.8
  title: Loan Reference Count on an MPT Asset
  description: Counts the Loans of FixedPrecision Vaults with payments remaining that are denominated in an MPT in the ReferenceCount of its MPTokenIssuance
  author: Jingchen Wu (@a1q123456)
  proposal-from: https://github.com/XRPLF/XRPL-Standards/discussions/190
  status: Draft
  category: Amendment
  requires: XLS-33.1
  created: 2026-12-01
  updated: 2026-12-10
</pre>

# 66.8 Loan Reference Count on an MPT Asset

## 1. Abstract

The `fixLendingProtocolV1_2` amendment keeps an `MPTokenIssuance` on the ledger while a counted Loan denominated in it has payments remaining:

1. [XLS-33.1](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md) adds a `ReferenceCount` field to the `MPTokenIssuance` and makes `MPTokenIssuanceDestroy` fail while the count is non-zero.
2. `LoanSet` increases the count when the new Loan is counted.
3. The count decreases when a counted Loan ends. A Loan ends when its `PaymentRemaining` reaches 0:
   - in the `LoanPay` that makes the last payment or repays the Loan in full.
   - in the `LoanManage` that defaults the Loan.

`LoanDelete` does not change the count.

A Loan is denominated in the `Asset` of the Vault that its `LoanBroker` belongs to. A Loan is _counted_ if that `Asset` is an `MPT` and the Vault is `FixedPrecision`, which is a Vault with `LEVersion` 2 ([XLS-65.7.1](../../XLS-0065-single-asset-vault/65.7-lending-protocol-v1_2/65.7.1-fixed-precision.md)). A Loan of a `Legacy` or `CashBasis` Vault is never counted.

This patch specifies items 2 and 3. It changes the parent [XLS-66](../README.md) `LoanSet`, `LoanPay` and `LoanManage` transactions only.

## 2. Motivation

`MPTokenIssuanceDestroy` requires only that no account holds a balance of the `MPT`. It checks that `OutstandingAmount` and `LockedAmount` are zero.

A Loan is a claim on the `MPT` that no balance records. The debt is a number on the `Loan`, the `LoanBroker` and the `Vault`. The following sequence therefore removes the asset while a Loan is outstanding:

1. A depositor places the `MPT` in a Vault and the Vault lends all of it to a borrower.
2. The borrower pays the borrowed amount to the issuer. `OutstandingAmount` falls to zero.
3. The issuer submits `MPTokenIssuanceDestroy`. The transaction succeeds.
4. The Loan can no longer be repaid, because the asset it is denominated in does not exist. `LoanPay` fails with `tecOBJECT_NOT_FOUND`.

The borrower does not need to be the issuer. Any holder may pay an `MPT` to its issuer.

A Loan in an `IOU` does not have this problem:

- An `IOU` has no issuance entry that can be destroyed.
- The issuer account cannot be deleted, because the `RippleState` of the Vault _pseudo-account_ is in the issuer's owner directory.

## 3. Specification

No fields are added or removed. [XLS-33.1 section 3.1.1](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#311-fields) defines `ReferenceCount`.

### 3.1 Transaction: `LoanSet`

#### 3.1.1 Failure Conditions

No failure conditions are added or removed.

#### 3.1.2 State Changes

Extend parent [section 3.8.6](../README.md#386-state-changes) step 1:

- Before `fixLendingProtocolV1_2`: `ReferenceCount` is not changed.
- `fixLendingProtocolV1_2`: If the Loan is counted (section 1), increase `MPTokenIssuance(Vault.Asset).ReferenceCount` by 1 ([XLS-33.1 section 3.1.1](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#311-fields)).

The share `MPTokenIssuance` of a Vault never has a `ReferenceCount`. `VaultCreate` rejects an `Asset` issued by a _pseudo-account_ ([XLS-65 section 3.2.5.2](../../XLS-0065-single-asset-vault/README.md#3252-protocol-level-failures) item 2), so no Loan is denominated in Vault shares.

#### 3.1.3 Invariants

Add to parent [section 3.8.7](../README.md#387-invariants):

- Before `fixLendingProtocolV1_2`: The checks do not apply.
- `fixLendingProtocolV1_2`:
  1. Only `LoanSet` increases a `ReferenceCount`. It increases the count of at most one `MPTokenIssuance`.
  2. A transaction increases `MPTokenIssuance(Vault.Asset).ReferenceCount` by 1 if and only if it creates a counted Loan of that Vault.

### 3.2 Release of the Count

This section adds to the `Loan` ledger entry of parent [section 3.2](../README.md#32-ledger-entry-loan).

A Loan _ends_ in a transaction if its `PaymentRemaining` is greater than 0 before the transaction and 0 after it. `LoanPay` (section 3.3) and `LoanManage` (section 3.4) end a Loan. Each of them then releases the count.

#### 3.2.1 State Changes

To release the count of a counted Loan, decrease `MPTokenIssuance(Vault.Asset).ReferenceCount` by 1. Remove the field if the result is 0.

The `MPTokenIssuance` exists and its `ReferenceCount` is above 0: `LoanSet` counted the Loan, and `MPTokenIssuanceDestroy` fails while the count is non-zero. A release that finds no `MPTokenIssuance` or a count of 0 is an internal error. (`tecINTERNAL`)

A Loan that is not counted releases nothing. The transaction that ends it does not read or modify the `MPTokenIssuance`.

#### 3.2.2 Invariants

- Before `fixLendingProtocolV1_2`: The checks do not apply.
- `fixLendingProtocolV1_2`:
  1. Only `LoanPay` and `LoanManage` decrease a `ReferenceCount`. Each decreases the count of at most one `MPTokenIssuance`.
  2. A transaction decreases `MPTokenIssuance(Vault.Asset).ReferenceCount` by 1 if and only if it ends a counted Loan of that Vault.

### 3.3 Transaction: `LoanPay`

#### 3.3.1 Failure Conditions

No failure conditions are added or removed.

#### 3.3.2 State Changes

Add to part 2 of parent [section 3.11.5](../README.md#3115-state-changes), after the `Loan` object is updated:

- Before `fixLendingProtocolV1_2`: `ReferenceCount` is not changed.
- `fixLendingProtocolV1_2`: If the Loan is counted and `Loan.PaymentRemaining` is 0 after the payment, release the count (section 3.2.1).

The rule applies to every payment that brings `PaymentRemaining` to 0. A full repayment and the last periodic payment are treated alike. A payment that leaves payments remaining does not change the count.

#### 3.3.3 Invariants

Add the checks of section 3.2.2 to parent [section 3.11.6](../README.md#3116-invariants).

### 3.4 Transaction: `LoanManage`

#### 3.4.1 Failure Conditions

No failure conditions are added or removed.

#### 3.4.2 State Changes

Add to step 1 (`tfLoanDefault`) of parent [section 3.10.5](../README.md#3105-state-changes), after the `Loan` object is updated:

- Before `fixLendingProtocolV1_2`: `ReferenceCount` is not changed.
- `fixLendingProtocolV1_2`: If the Loan is counted, release the count (section 3.2.1). A default sets `Loan.PaymentRemaining` to 0.

`tfLoanImpair` and `tfLoanUnimpair` do not change the count. An impaired Loan still has payments remaining.

#### 3.4.3 Invariants

Add the checks of section 3.2.2 to parent [section 3.10.6](../README.md#3106-invariants).

### 3.5 Transaction: `LoanDelete`

`LoanDelete` is unchanged. It requires `Loan.PaymentRemaining` to be 0 (parent [section 3.9.3.2](../README.md#3932-protocol-level-failures) item 2), so the count of the Loan was released when the Loan ended.

## 4. Rationale

**The count covers Loans and not Vaults.** Only a Loan needs the issuance when no account holds the `MPT`:

| Object                                  | Needs the issuance when no account holds the `MPT`?                                                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Loan` with payments remaining          | Yes. `LoanPay` transfers the asset.                                                                                                                    |
| `Loan` with no payments remaining       | No. `LoanPay` and `LoanManage` reject the Loan, and `LoanDelete` transfers no asset.                                                                   |
| Empty `Vault`                           | No. `VaultDelete` deletes the `MPToken` of the Vault _pseudo-account_ and places no condition on the asset.                                            |
| `LoanBroker` with `CoverAvailable` of 0 | No. The asset checks of `LoanBrokerDelete` apply only when `CoverAvailable > 0` (parent [section 3.4.3.2](../README.md#3432-protocol-level-failures)). |

The two counts also differ in who can keep an issuance on the ledger:

| Count  | Who can keep the issuance on the ledger                                                                                      |
| ------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Vaults | Any account that creates an empty Vault for the `MPT`. The account never needs to hold the `MPT`.                            |
| Loans  | An account that deposits the `MPT` in a Vault and borrows it, for as long as the Loan has payments remaining. See section 6. |

**The count follows the payments remaining and not the `Loan` entry.** The count is released when the Loan ends and not when it is deleted:

- A Loan that has ended no longer needs the issuance. The table above shows that no transaction on such a Loan transfers the asset.
- Only the Borrower or the `LoanBroker` owner may submit `LoanDelete` (parent [section 3.2.6](../README.md#326-deletion)). A count held until `LoanDelete` would let either of them keep the issuance on the ledger permanently, at no cost other than owner reserves, by leaving a repaid Loan undeleted.
- The cost is that three transactions modify the count instead of two. The invariants of sections 3.1.3 and 3.2.2 bind each change to a Loan that is created or ends in the same transaction.

**The count covers Loans of `FixedPrecision` Vaults only.** The transaction that ends a Loan must know whether `LoanSet` counted it. A Loan carries no record of that, and a release for a Loan that was never counted would take the count of another Loan in the same `MPT`:

- A Loan created before `fixLendingProtocolV1_2` was never counted. An issuer could borrow before the amendment, end that Loan after it, and so remove the count of a later Loan.
- `VaultCreate` makes a Vault `FixedPrecision` only with `fixLendingProtocolV1_2` enabled, or with another amendment that must not be enabled before it (section 6). Every Loan of such a Vault is therefore created with `fixLendingProtocolV1_2` enabled and is counted. The Vault of a Loan therefore tells whether the Loan was counted, when the Loan is created and when it ends.
- The release can then be strict. A missing issuance or a count of 0 is an error and not a case to tolerate (section 3.2.1), and the invariants require an exact match (sections 3.1.3 and 3.2.2).
- The cost is that a Loan of a `Legacy` or `CashBasis` Vault is not protected, also when it is created after the amendment. See section 6.

**The count is a field of its own.** [XLS-33.1 section 4](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#4-rationale) explains why `OutstandingAmount`, `LockedAmount` and a flag cannot record the reference.

**The issuer is still allowed to borrow.** Refusing a Loan to the issuer of the asset does not prevent the sequence in the Motivation, because any other borrower can pay the borrowed amount to the issuer.

## 5. Test Plan

Each case runs with `fixLendingProtocolV1_2` enabled unless it states otherwise. [XLS-33.1 section 5](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#5-test-plan) covers `MPTokenIssuanceDestroy`.

| Case | Scenario                                                                                                                               | Expected result                                                                                                                       |
| :--: | :------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
|  1   | `LoanSet` on a `FixedPrecision` Vault whose `Asset` is an `MPT`.                                                                       | `ReferenceCount` appears with the value 1.                                                                                            |
|  2   | A second `LoanSet` in the same `MPT` through a different Vault.                                                                        | `ReferenceCount` is 2.                                                                                                                |
|  3   | `LoanPay` that leaves payments remaining.                                                                                              | `ReferenceCount` is unchanged.                                                                                                        |
|  4   | `LoanPay` that makes the last periodic payment of one of the two Loans.                                                                | `ReferenceCount` is 1. `MPTokenIssuanceDestroy` fails with `tecHAS_OBLIGATIONS`.                                                      |
|  5   | `LoanPay` with `tfLoanFullPayment` on the last Loan.                                                                                   | `ReferenceCount` is removed. `MPTokenIssuanceDestroy` succeeds once `OutstandingAmount` is 0.                                         |
|  6   | `LoanManage` with `tfLoanDefault`, also while the issuance is locked.                                                                  | `ReferenceCount` decreases by 1.                                                                                                      |
|  7   | `LoanManage` with `tfLoanImpair` or `tfLoanUnimpair`.                                                                                  | `ReferenceCount` is unchanged. `MPTokenIssuanceDestroy` fails with `tecHAS_OBLIGATIONS`.                                              |
|  8   | `LoanDelete` of a Loan that has ended.                                                                                                 | `ReferenceCount` is unchanged.                                                                                                        |
|  9   | `LoanDelete`, `LoanBrokerDelete` and `VaultDelete` after cases 5 or 6 and a destroyed issuance.                                        | `tesSUCCESS`                                                                                                                          |
|  10  | A new `LoanSet` in the `MPT` after the count returned to 0.                                                                            | `ReferenceCount` appears with the value 1.                                                                                            |
|  11  | `LoanSet`, `LoanPay` or `LoanManage` that fails with a `tec` code.                                                                     | `ReferenceCount` is unchanged.                                                                                                        |
|  12  | `LoanSet`, `LoanPay` and `LoanManage` on a Vault whose `Asset` is `XRP` or an `IOU`.                                                   | No `MPTokenIssuance` is modified.                                                                                                     |
|  13  | The sequence in section 2.                                                                                                             | Step 3 fails with `tecHAS_OBLIGATIONS`. The `MPTokenIssuance` remains.                                                                |
|  14  | The sequence in section 2 with `fixLendingProtocolV1_2` disabled.                                                                      | Step 3 succeeds. No transaction sets a `ReferenceCount`.                                                                              |
|  15  | `LoanSet` in an `MPT` on a Vault that is not `FixedPrecision`, then the sequence in section 2.                                         | No `ReferenceCount` is set. `MPTokenIssuanceDestroy` succeeds while the Loan has payments remaining. The Loan can still be defaulted. |
|  16  | A Loan created before `fixLendingProtocolV1_2` is paid off or defaulted while a counted Loan in the same `MPT` has payments remaining. | `tesSUCCESS`. `ReferenceCount` stays 1. `MPTokenIssuanceDestroy` fails with `tecHAS_OBLIGATIONS` while `OutstandingAmount` is 0.      |
|  17  | A transaction that breaks one check of section 3.1.3 or 3.2.2.                                                                         | `tecINVARIANT_FAILED`                                                                                                                 |

Case 17 is repeated for each check. It includes a `LoanDelete` that decreases the count, and a count that changes when a Loan that is not counted is created or ends in the same `MPT`.

## 6. Security Considerations

**A counted Loan blocks the destruction of the issuance while it has payments remaining.** A Loan that is fully paid or defaulted no longer holds the count, whether or not it is deleted.

- The issuer cannot remove the count. An issuer with `lsfMPTCanClawback` can claw back every balance of the `MPT`, but it can neither pay off nor default a Loan, so `MPTokenIssuanceDestroy` still fails until the Borrower or the `LoanBroker` owner ends the Loan. The owner reserve of the issuance stays locked for that time.
- The Borrower releases the count by paying the Loan off. Only the Borrower may submit `LoanPay`.
- The `LoanBroker` owner releases the count by defaulting the Loan. Only the `LoanBroker` owner may submit `LoanManage`, and a default is possible only after the grace period of a missed payment (parent [section 3.10.4.2](../README.md#31042-protocol-level-failures)).
- An `MPT` without `lsfMPTCanTransfer` cannot be the asset of a Vault ([XLS-65 section 3.2.5.2](../../XLS-0065-single-asset-vault/README.md#3252-protocol-level-failures) item 1). Its issuance is therefore never counted.

**A holder can keep the issuance on the ledger for as long as a Loan runs.** One account may be the Vault owner, the `LoanBroker` owner and the Borrower. `LoanSet` takes `Account` as the Borrower when `Account` is the `LoanBroker` owner and `Counterparty` is absent. The two signatures then come from the same account.

1. The account creates a Vault and a `LoanBroker` for the `MPT` and deposits 1 unit.
2. The account borrows the unit from itself.
3. The account neither pays the Loan off nor defaults it. The count stays 1. No other account can do either.

The consequences are as follows:

- Before `fixLendingProtocolV1_2` a holder blocks `MPTokenIssuanceDestroy` only while it holds a balance. An issuer with `lsfMPTCanClawback` can remove that balance. Clawback does not remove a Loan.
- The account does not recover the owner reserves of the Loan, the `LoanBroker` and the Vault while the Loan exists. `LoanBrokerDelete` and `VaultDelete` fail while the Loan exists. This is the only cost.
- `lsfMPTRequireAuth` limits the case to accounts that the issuer has authorized, because `LoanSet` requires the Borrower to be authorized.
- The protocol cannot distinguish this Loan from any other Loan with payments remaining.
- A Loan that has ended cannot be used in this way. Leaving a repaid or defaulted Loan undeleted does not hold the count.

**A Loan of a Vault that is not `FixedPrecision` is not counted.** This includes every Loan created before `fixLendingProtocolV1_2`, and a Loan created after it on a `Legacy` or `CashBasis` Vault:

- It does not block `MPTokenIssuanceDestroy`. The sequence in section 2 remains possible for it.
- It never changes a count, so its ending cannot release the count of another Loan in the same `MPT`.

**`fixLendingProtocolV1_2` must be enabled no later than any other amendment under which a `FixedPrecision` Vault can be created.** A Loan of a `FixedPrecision` Vault that is created without `fixLendingProtocolV1_2` is not counted, and the release fails when that Loan ends (section 3.2.1). The Loan could then be neither paid off nor defaulted.

**The count protects the existence of the asset only.**

- It does not oblige the issuer to issue the amount that a borrower needs to repay a Loan.
- It does not prevent a borrower from defaulting.
- [XLS-33.1 section 6](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#6-security-considerations) states what the count leaves unchanged for the issuer.

**The invariants bound the count.**

- No transaction other than `LoanSet`, `LoanPay` and `LoanManage` can change it ([XLS-33.1 section 3.1.3](../../XLS-0033-multi-purpose-tokens/33.1-fix-lending-protocol-v1_2/README.md#313-invariants)).
- A transaction that creates a counted Loan must increase the count of `MPTokenIssuance(Vault.Asset)` (section 3.1.3). A `LoanSet` therefore fails an invariant if it omits the count or changes the count of a different issuance.
- A transaction that decreases a count must end a counted Loan in that `MPT` (section 3.2.2). A Loan therefore releases only the count of its own asset, and releases it once. A Loan that is not counted releases none.
