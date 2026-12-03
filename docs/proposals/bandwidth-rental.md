# Proposal: enable BANDWIDTH rentals on the Energy Rental market

**Status:** draft for discussion
**Target:** Energy Rental market (`MarketProxy` at `TU2MJ5Veik1LRAgjeSzEdvmDYx7mefJZvd` on mainnet)

## Summary

The Energy Rental market already models two resource types — the developer docs
define `resourceType 0 = bandwidth, 1 = energy`, and the deployed ABI carries
`supportsResourceType(uint256)`, `setBandwidthRentalRateModel` and a
`BandwidthRentalRateModelUpdated` event — but bandwidth is switched off on
mainnet:

```
supportsResourceType(0)  -> false
_stableRate(0)           -> 0
revert string in MarketG1: "only energy rent market is implemented"
```

This proposal asks JustLend DAO to finish and enable the bandwidth side of the
market: `rentResource(receiver, amount, 0)` with the same position mechanics
(security deposit, prepaid rent, liquidation) that energy rentals use today.

## Motivation

Sponsored ("gas-free") TRC-20 transfers are one of the fastest-growing
integration patterns on TRON: wallets, exchanges and payment processors cover
resources so end users can move USDT while holding zero TRX. Every such
transfer needs two resources:

- **energy** (~65k–131k per USDT transfer) — rentable from JustLend on-chain
  today, and that is exactly why sponsors integrate this market;
- **bandwidth** (~300–400 per transfer) — *not* rentable here, so sponsors must
  either lock their own Stake 2.0 bandwidth (~1.6 bandwidth per staked TRX per
  day, i.e. roughly 200+ TRX of principal per daily transfer of standing
  capacity) or buy bandwidth from off-chain rental vendors through custodial
  HTTP APIs with prepaid balances.

The result is an awkward split: the energy half of a sponsored transfer is
on-chain, auditable and atomic; the bandwidth half depends on an off-chain
counterparty. Off-chain books already price short-term bandwidth around
~600 sun per unit against the network's 1,000 sun burn price, so the demand
and the margin both exist — they are currently captured entirely by off-chain
vendors instead of sTRX stakers.

Bandwidth is also the cheaper and simpler resource to pool: it regenerates
daily like energy, uses the same Stake 2.0 delegation primitives, and the
rental sizes are small (a few hundred units per transfer), so even a modest
bandwidth pool would serve a large transfer volume.

## What enabling it appears to involve

From the outside, the scaffolding already exists; the missing pieces seem to
be:

1. a bandwidth rate model (`setBandwidthRentalRateModel` is already in the
   ABI, with its update event);
2. a bandwidth-side stake pool (the sTRX vault currently stakes for energy;
   bandwidth needs `freezebalancev2(amount, 0)` positions to delegate from);
3. flipping `supportsResourceType(0)` and lifting the
   "only energy rent market is implemented" guard;
4. liquidation-bot and UI coverage for type-0 positions.

The position mechanics (one position per `(renter, receiver, resourceType)`,
0.05% / 40 TRX minimum deposit, prepay with the one-day buffer, permissionless
liquidation) carry over unchanged — the tuple key already includes the
resource type.

## Questions for the team

1. Is bandwidth rental on the roadmap? If it was deliberately parked, what was
   the blocker — rate-model design, pool sizing, or lack of demand signal at
   the time? (This proposal is a demand signal.)
2. Would bandwidth share the sTRX pool or use a separate bandwidth-staked
   vault?
3. Are smart contracts supported as **renters** (`msg.sender` of
   `rentResource`)? The docs restrict the *receiver* to activated,
   non-contract accounts, but say nothing about the caller. Sponsorship
   services increasingly want to rent from an on-chain treasury contract
   rather than a hot EOA, for custody reasons. If contract renters are
   intended to be supported, documenting that would help integrators; if not,
   that restriction matters to know before building.
4. Could the `MarketG1` implementation (`TNoHbPuBQrVanVf9qxUsSvHdB2eDkeDAKD`)
   be source-verified on Tronscan? This repository contains the lending core
   but not the rental market, so integrators currently reverse-engineer the
   ABI and revert strings.

## Who benefits

- **sTRX stakers / the DAO**: new fee stream on stake that is otherwise cheap
  to carry; captures volume that currently pays off-chain vendors.
- **Sponsors and wallets**: one on-chain venue for both resources, one
  position lifecycle, no custodial prepaid accounts for the bandwidth leg.
- **End users**: cheaper sponsored transfers — the bandwidth leg's off-chain
  vendor margin and operational overhead are competed away by an open market.
