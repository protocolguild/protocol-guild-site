---
title: "RAI Dollar Takes the Protocol Guild Pledge"
excerpt: "RAI Dollar pledges 1% of the MOAI supply to Ethereum core development, out of the team's own allocation"
coverImage: '/20261216-raidollar-pledge/raidollar_pledge.png'
date: '2026-12-16'
---

Protocol Guild is proud to announce that the RAI Dollar team has taken the [1% Pledge](https://www.protocolguild.org/blog/20240130-protocol-guild-pledge), committing 1% of the MOAI token supply, the protocol's value-capture token, to Ethereum's core contributors.

RAI Dollar is built by members of the original RAI team. Where RAI floated against a moving redemption price, RD is a USD-denominated stablecoin that targets $1.

**What RAI Dollar Is**

RAI Dollar is a lending protocol on Ethereum. Borrowers lock WETH, wstETH, rETH, weETH, WBTC, tBTC or PAXG in a trove and mint RD against it. There's no fixed term and no repayment schedule; the only obligation is keeping the collateral ratio above the branch minimum, which is 110% on WETH and higher elsewhere.

Most stablecoins come with an administrator. Someone can pause the contract, swap an oracle, change a parameter when conditions shift. RAI Dollar has none of that. No governance vote, no admin keys, no upgrade path, no multisig holding the power to pause a contract or swap an oracle. "A certain lineage of stablecoins has rejected that design," the team writes, "instead choosing to deploy code that can't be changed and stablecoins that can't be frozen or censored."

That extends to the token: RD can't be frozen or blacklisted. If an issuer-controlled collateral does freeze or upgrade, that branch winds down on a schedule fixed in code while the others keep running, so the damage stays in its lane. The peg is defended by a controller reading RD's market price. Bad debt left after a shutdown gets paid down out of protocol fees. No treasury top-up, no vote.

RD behaves like any ERC-20. You can buy it, spend it, or be paid in it, and any holder can redeem it for collateral at par less small fees, which is what puts a floor under the price. It can also earn: deposits into a Stability Pool absorb liquidations and pay out collateral, a share of borrow interest in RD and MOAI, while RD/USDC and RD/USDT liquidity can be staked for MOAI and RD. MOAI itself can be staked for a share of protocol fees, paid in RD.

**An Immutable Dependency**

Immutability changes the risk calculus, and it is why this pledge makes particular sense.

Most protocols keep upgradability as a safety net. RAI Dollar deliberately gives it up: the code that launches is the code that runs, which is what lets people rely on it without trusting anyone to maintain it. That choice ties the protocol's long-term guarantees to Ethereum's. A stable, predictable and secure base layer is what makes immutable applications possible at all, and it is the foundation RAI Dollar has chosen to build on for the long haul.

That layer is what Protocol Guild funds. Client developers, researchers and cryptographers, the people who keep it from breaking. Most projects can call that an important dependency. A protocol with no admin keys cannot call it anything else.

**Out of the Team/Investor Allocation**

The 1% comes out of the team and investor allocation, so nobody else gets diluted. It sits in Sablier Lockup Linear streams created at deployment: fully locked for the first year, then vesting linearly over the next two and a half. Vested funds go to Protocol Guild's Split contract, which distributes to the membership, currently 179 of Ethereum's core protocol contributors.

RAI Dollar is pre-launch, partway through an audit with Pashov Audit Group, with audit support through the Ethereum Foundation's Audit Subsidy Program, targeting Q1 2027. Committing now means committing before there is anything to point at.

**Why This Matters**

Most of the money on Ethereum sits behind an admin key - the largest stablecoins can freeze balances and blacklist addresses. Often that is the right trade. However, RAI Dollar is a bet that a good deal of onchain finance wants the other one, and that only works if the base layer is trustworthy enough not to need a committee. That trustworthiness is what Protocol Guild contributors spend their days maintaining.

We are thrilled to welcome RAI Dollar to the growing cohort of Ethereum-based projects who have taken the 1% pledge. In chronological order: [Ether.fi](https://twitter.com/ether_fi/status/1752376059394408458), [PWN DAO](https://twitter.com/pwndao/status/1755597590979367163), [Taiko](https://twitter.com/taikoxyz/status/1755609928167981330), [Credit Guild](https://x.com/CreditGuild/status/1756408591404384522), [Member](https://x.com/gamiwtf/status/1757592643884957852), [EthStorage](https://x.com/EthStorage/status/1765907076029804886), [Sendit](https://x.com/gamiwtf/status/1773901096488153562), [Penjamin Blinkerton](https://x.com/PenCoinBase/status/1790563158181957823), [Re.al](https://x.com/real_rwa/status/1817939526951793113), [Puffer](https://x.com/puffer_finance/status/1844234772274729416), [EigenLayer](https://x.com/eigenfoundation/status/1867283577093902802), [Aligned](https://x.com/AlignedFndn/status/1867283345861743002), [INTMAX](https://x.com/intmaxIO/status/1880233654036901994), [Shape](https://x.com/bonafidehan/status/1904609332563476926), [Yodl](https://x.com/yodlpay/status/1963225504586309760), [Ascend](https://x.com/AscendFi/status/2001345202544623759), [Shutter DAO](https://www.protocolguild.org/blog/20260203-shutter-takes-1-percent-pledge), [Aztec Foundation](https://www.protocolguild.org/blog/20260512-aztec-pledge), [Silverchat](https://x.com/silverchat_coin/status/2106571987900338506) and [Armada](https://www.protocolguild.org/blog/20261012-armada-pledge).

## About RAI Dollar

RAI Dollar is an immutable stablecoin lending protocol on Ethereum, built by members of the original RAI team. Seven isolated collateral branches, an automated peg controller, redemptions setting the floor, and no governance, no admin keys, no upgrade path. Pre-launch, with a public testnet live.

Learn more: [Website](https://www.raidollar.tech/) - [Docs](https://docs.raidollar.tech/) - [X](https://x.com/rai_dollar) - [Discord](https://discord.gg/ccfyyumaNr)

## About Protocol Guild

Protocol Guild is a peer-managed collective of Ethereum protocol contributors and the leading independent organization dedicated to sustainable funding for core development. Since 2022, Protocol Guild has distributed more than $40m directly to the individuals stewarding Ethereum protocol upgrades and maintenance.

Learn more: [Website](https://www.protocolguild.org/) - [Docs](https://protocol-guild.readthedocs.io/en/latest/index.html) - [Dune](https://dune.com/protocolguild/protocol-guild) - [X](https://x.com/ProtocolGuild)
