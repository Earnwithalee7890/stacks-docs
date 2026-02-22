# Clarity Security Workshop: Mastering Contract Safety

## Introduction to the Workshop

Security in Clarity is a shared responsibility between the language design and the developer's logic. While Clarity prevents many common smart contract vulnerabilities (like reentrancy or integer overflows), logic errors, trait misuse, and authorization bypasses remain significant risks.

This workshop provides a series of "Bad vs. Good" patterns, audit checklists, and deep-dives into specific security scenarios.

---

## Part 1: Authorization and Access Control

### 1.1. Tx-Sender vs Contract-Caller
Always use `contract-caller` for internal authorization unless you explicitly need to know who the original initiator of the transaction was.

**Vulnerable Code:**
```clarity
(define-public (admin-withdrawal (amount uint))
    (begin
        (asserts! (is-eq tx-sender (var-get admin)) (err u403))
        (as-contract (stx-transfer? amount (as-contract tx-sender) tx-sender))
    )
)
```
*Why it's bad*: Malicious contracts can trick the admin into calling a function that then calls this one.

**Secure Code:**
```clarity
(define-public (admin-withdrawal (amount uint))
    (begin
        (asserts! (is-eq contract-caller (var-get admin)) (err u403))
        (as-contract (stx-transfer? amount (as-contract tx-sender) (var-get admin)))
    )
)
```

### 1.2. Administrative Roles
For complex protocols, move beyond a single admin to a "Roles" based approach.

```clarity
(define-map roles principal (list 5 (buff 20)))

(define-public (is-authorized (user principal) (role (buff 20)))
    (match (map-get? roles user)
        current-roles (ok (is-some (index-of current-roles role)))
        (err u404)
    )
)
```

---

## Part 2: State Integrity and the CAM Pattern

The **Check-Act-Modify** pattern is the gold standard for smart contract logic.

### 2.1. Basic CAM Application
**Problem**: Updating state before verifying that an external transfer succeeded.

**Pattern Audit:**
1. **Check**: Does the user have the balance? (asserts!)
2. **Act**: Transfer the STX. (try!)
3. **Modify**: Update the internal balance map. (ok)

### 2.2. Handling Internal State Mismatch
In some scenarios, you may update internal variable `A` but forget to update `B`. Always group related state changes.

---

## Part 3: Trait Security and Whitelisting

Traits are powerful but dangerous. A trait is essentially a "Contract Interface" that can be pointed to ANY contract.

### 3.1. The Trait Injection Attack
If you accept a trait `<token-trait>` and use it to calculate values, the caller can pass a contract that returns malicious values.

### 3.2. Whitelisting implementation
```clarity
(define-map authorized-pools principal bool)

(define-public (swap (pool <pool-trait>) (token <token-trait>) (amount uint))
    (begin
        (asserts! (default-to false (map-get? authorized-pools (contract-of pool))) (err u403))
        ;; ... swap logic
    )
)
```

---

## Part 4: Arithmetic Safety

Clarity protects against overflow, but not against logical precision loss or intermediate calculation errors.

### 4.1. Precision Loss
**Vulnerable**: `(/ (* amount fee) u100)`
**Secure**: Ensure you multiply first, and if the fee is small, scale it up (e.g., using u10000 for basis points).

### 4.2. Handling Division by Zero
Always verify denominators are non-zero before dividing.

---

## Part 5: Public vs. Private vs. Read-Only

Understanding visibility is a security feature.

- **Public**: Broadcasters can call directly. Must return a `response`.
- **Private**: Only internal utility.
- **Read-Only**: Cannot mutate state. No gas cost for off-chain calls.

---

## Part 6: Post-Conditions for Developers

Post-conditions are not just for users. They are a contract's "Last Line of Defense."

### 6.1. Suggesting Post-Conditions
Documentation should clearly state which post-conditions are expected for each function.

---

## Part 7: Audit Case Study - "The Empty Vault"

Imagine a vault contract where the `withdraw` function doesn't check if the user has a balance before calling `stx-transfer?`.

**The Bug:**
```clarity
(define-public (withdraw (amount uint))
    (as-contract (stx-transfer? amount tx-sender tx-sender))
)
```

**The Audit Fix:**
1. Add `(asserts! (>= (get-balance tx-sender) amount) (err u400))`.
2. Add a `(try! ...)` around the transfer.
3. Update internal user balance.

---

## Part 8: Audit Case Study - "The Malicious Trait"

**The Bug:** A contract that calculates rewards based on a price returned from a trait-based oracle.
**The Audit Fix**: Whitelist authorized oracles.

---

## Part 9: Formal Verification and Clarity

Because Clarity is decidable, it is a prime candidate for formal verification tools. 

- **Z3**: Used for proving invariants.
- **Clarinet PBT**: Property-based testing.

---

## Part 10: Security Best Practices Checklist

- [ ] Use `contract-caller` for admin checks.
- [ ] Use `try!` for all cross-contract calls.
- [ ] Implement a circuit breaker (pause).
- [ ] Whitelist all trait inputs.
- [ ] Multiply before dividing.
- [ ] Test with `clarinet console --fork mainnet`.
- [ ] Check for intermediate arithmetic overflows.
- [ ] Avoid `as-contract` unless necessary for escrow.
- [ ] Use meaningful error codes (u101, u102...).
- [ ] Emit events for all significant state changes.

---

## Workshop Conclusion

Security is a mindset, not a destination. By following these patterns and regularly auditing your logic, you can build contracts that the Stacks community can trust.

---
*End of Workshop*
