# Clarity Advanced Examples: Patterns in Practice

This document provides a collection of production-ready, annotated Clarity code examples for common advanced use cases.

---

## 1. Advanced DeFi Swap with Post-Condition Safety

This example demonstrates a constant-product swap (similar to Uniswap v2) with specific attention to gas optimization and post-condition friendliness.

```clarity
;; de-fi-swap.clar
;; Constant-product AMM example (x * y = k)

(define-constant ERR_ZERO_AMOUNT (err u100))
(define-constant ERR_INSUFFICIENT_LIQUIDITY (err u101))
(define-constant ERR_SLIPPAGE_TOO_HIGH (err u102))

(define-data-var reserve-x uint u0)
(define-data-var reserve-y uint u0)

;; @desc Perform a swap of Token X for Token Y
;; @param amount-in The amount of Token X to swap
;; @param min-amount-out Minimum amount of Token Y expected (slippage control)
(define-public (swap-x-for-y (amount-in uint) (min-amount-out uint))
    (let (
        (current-reserve-x (var-get reserve-x))
        (current-reserve-y (var-get reserve-y))
        ;; Formula: amount-out = (amount-in * reserve-y * 997) / (reserve-x * 1000 + amount-in * 997)
        (amount-in-with-fee (* amount-in u997))
        (numerator (* amount-in-with-fee current-reserve-y))
        (denominator (+ (* current-reserve-x u1000) amount-in-with-fee))
        (amount-out (/ numerator denominator))
    )
        ;; Check inputs
        (asserts! (> amount-in u0) ERR_ZERO_AMOUNT)
        (asserts! (> current-reserve-y u0) ERR_INSUFFICIENT_LIQUIDITY)
        (asserts! (>= amount-out min-amount-out) ERR_SLIPPAGE_TOO_HIGH)

        ;; Transfers
        ;; Note: User must set post-conditions for Token X transfer out
        (try! (stx-transfer? amount-in tx-sender (as-contract tx-sender)))
        ;; Note: Contract must have enough Token Y to send to user
        (try! (as-contract (stx-transfer? amount-out (as-contract tx-sender) tx-sender)))

        ;; Update State
        (var-set reserve-x (+ current-reserve-x amount-in))
        (var-set reserve-y (- current-reserve-y amount-out))

        (print { event: "swap", user: tx-sender, in: amount-in, out: amount-out })
        (ok amount-out)
    )
)
```

---

## 2. Professional NFT Marketplace with Shared Escrow

This example shows how to build a marketplace that supports multiple NFT collections using traits.

```clarity
;; nft-marketplace.clar
(use-trait nft-trait 'SP2PABAF9FTAJYNFZH93XENAJ8FVY99RRM50D2JG9.nft-trait.nft-trait)

(define-map listings 
    { collection: principal, token-id: uint } 
    { price: uint, seller: principal }
)

;; @desc List an NFT for sale
(define-public (list-nft (collection <nft-trait>) (token-id uint) (price uint))
    (begin
        (asserts! (> price u0) (err u400))
        ;; Verify ownership (trait call)
        (asserts! (is-eq (some tx-sender) (unwrap! (contract-call? collection get-owner token-id) (err u404))) (err u401))
        
        ;; Transfer NFT to marketplace escrow
        (try! (contract-call? collection transfer token-id tx-sender (as-contract tx-sender)))
        
        ;; Record listing
        (map-set listings 
            { collection: (contract-of collection), token-id: token-id } 
            { price: price, seller: tx-sender }
        )
        
        (ok true)
    )
)

;; @desc Buy a listed NFT
(define-public (buy-nft (collection <nft-trait>) (token-id uint))
    (let (
        (listing (unwrap! (map-get? listings { collection: (contract-of collection), token-id: token-id }) (err u404)))
        (price (get price listing))
        (seller (get seller listing))
    )
        ;; Transfer payment from buyer to seller
        (try! (stx-transfer? price tx-sender seller))
        
        ;; Transfer NFT from escrow to buyer
        (try! (as-contract (contract-call? collection transfer token-id (as-contract tx-sender) tx-sender)))
        
        ;; Remove listing
        (map-delete listings { collection: (contract-of collection), token-id: token-id })
        
        (ok true)
    )
)
```

---

## 3. Advanced Governance: Multi-Action Proposals

This example demonstrates how a DAO can execute multiple actions in a single proposal.

```clarity
;; dao-governance.clar

(define-trait proposal-action-trait
    (
        (execute (uint) (response bool uint))
    )
)

(define-map proposals uint { actions: (list 10 principal), votes-for: uint, status: (string-ascii 10) })

(define-public (execute-proposal (proposal-id uint) (actions (list 10 <proposal-action-trait>)))
    (let (
        (proposal (unwrap! (map-get? proposals proposal-id) (err u404)))
    )
        ;; Check if proposal passed
        (asserts! (is-eq (get status proposal) "passed") (err u403))
        
        ;; Execute each action in the list
        (map execute-action actions)
        
        (ok true)
    )
)

(define-private (execute-action (action <proposal-action-trait>))
    ;; Call the execute function of the action contract
    (contract-call? action execute u0)
)
```

---

## 4. Efficient Stacking Reward Distribution

This pattern demonstrates how to handle rewards for thousands of users without iterating over a list.

```clarity
;; reward-distributor.clar

(define-map user-shares principal uint)
(define-data-var total-shares uint u0)
(define-data-var reward-index uint u0)
(define-map user-reward-index principal uint)

;; @desc Update the global reward index when new rewards are deposited
(define-public (deposit-rewards (amount uint))
    (begin
        (var-set reward-index (+ (var-get reward-index) (/ (* amount u1000000) (var-get total-shares))))
        (ok true)
    )
)

;; @desc Claim rewards for a user (index-based calculation)
(define-public (claim)
    (let (
        (shares (default-to u0 (map-get? user-shares tx-sender)))
        (last-index (default-to u0 (map-get? user-reward-index tx-sender)))
        (current-index (var-get reward-index))
        (rewards (/ (* shares (- current-index last-index)) u1000000))
    )
        (asserts! (> rewards u0) (err u400))
        (try! (as-contract (stx-transfer? rewards (as-contract tx-sender) tx-sender)))
        (map-set user-reward-index tx-sender current-index)
        (ok rewards)
    )
)
```

---

## 5. Metadata-Driven Dynamic NFTs

Demonstrating how to change NFT metadata based on on-chain triggers.

```clarity
;; dynamic-nft.clar

(define-map level-data uint uint)

(define-public (evolve (id uint))
    (let ((current-level (default-to u1 (map-get? level-data id))))
        (begin
            ;; Check evolve requirements (e.g. payment or action)
            (map-set level-data id (+ current-level u1))
            (ok true)
        )
    )
)

(define-read-only (get-token-uri (id uint))
    (let ((level (default-to u1 (map-get? level-data id))))
        (ok (some (concat "https://api.example.com/nft/" (uint-to-string-ascii id) "?level=" (uint-to-string-ascii level))))
    )
)
```

---

## Conclusion

These examples represent common building blocks for Stacks applications. When using them, always remember to adapt them to your specific security requirements and perform thorough testing with Clarinet.

---
*End of Examples*
