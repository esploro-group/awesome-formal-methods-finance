# Awesome Formal Methods for Finance

A curated list of formal methods applied to finance: theorem provers, model checkers, verified domain-specific languages and the formal end of property-based testing, used on financial contracts, trading systems, market mechanisms, payments, ledgers, regulation and tax.

## Why a proof is different from a test

A test runs a program on a handful of example inputs and checks the answers. If the examples pass, you know the program works *for those examples*. A matching engine can pass ten thousand tests and still mis-order two trades that arrive in the same microsecond, because nobody wrote that test.

A formal method states the rule once, as precise mathematics ("no order is ever filled at a worse price than its limit"; "money in equals money out"), and then a tool checks that the rule holds for **every** possible input, not only the ones someone thought of. A theorem prover such as Lean, Coq (now Rocq) or Isabelle builds a step-by-step proof that a small, trusted program called a *kernel* re-checks mechanically. A model checker such as TLA+'s TLC or Tamarin searches every reachable state of a system design and returns a concrete counterexample if the rule can break.

Two limits are worth keeping in mind. A proof is only as good as the statement being proved: if the rule is written down wrongly, the proof proves the wrong thing. And a proof covers the model or code that was checked, not the surrounding systems it runs on. The entries below say what was checked, and with which tool.

Each entry is tagged with its main tool or language, for example `Lean 4`, `Coq`, `Isabelle`, `TLA+`. Papers behind a paywall are marked `paywalled`, with an open version linked where one exists.

## Contents

- [Introductions and surveys](#introductions-and-surveys)
- [Lean 4](#lean-4)
  - [Mathematical finance and economics](#mathematical-finance-and-economics)
  - [Markets and DeFi](#markets-and-defi)
  - [Regulation](#regulation)
  - [Foundations used by the projects above](#foundations-used-by-the-projects-above)
- [Financial contract languages](#financial-contract-languages)
- [Trading systems and market mechanisms](#trading-systems-and-market-mechanisms)
- [Payments, ledgers and settlement](#payments-ledgers-and-settlement)
- [Regulation, tax and benefits](#regulation-tax-and-benefits)
- [DeFi and smart contracts](#defi-and-smart-contracts)
- [Venues](#venues)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [Licence](#licence)

## Introductions and surveys

- [A Survey of Smart Contract Formal Specification and Verification](https://arxiv.org/abs/2008.02712) - Survey of formal methods for smart contracts, including the financial contract languages Marlowe and Findel and semantics developed in Coq, Isabelle/HOL and Agda. `paper`
- [Adventures in Formalisation: Financial Contracts, Modules, and Two-Level Type Theory](https://arxiv.org/abs/1811.11317) - Doctoral thesis whose first part develops a Coq-certified compilation of a financial contract language to payoff expressions. `Coq` `thesis`
- [Composing contracts: an adventure in financial engineering](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/contracts.pdf) - Peyton Jones, Eber and Seward's ICFP 2000 paper giving a combinator library for financial contracts with a compositional semantics for their value. `Haskell` `paper`
- [Formal Verification of Financial Algorithms](https://link.springer.com/chapter/10.1007/978-3-319-63046-5_3) - Passmore and Ignatovich's CADE 2017 paper on applying the Imandra system to exchange matching logic, dark pools and FIX connectivity ([open talk slides](https://www.cs.utexas.edu/~moore/acl2/workshop-2017/slides-accepted/Passmore-AI-ACL2-2017-export.pdf)). `Imandra` `paper` `paywalled`
- [Languages for Smart and Computable Contracts](https://arxiv.org/abs/2104.03764) - Survey of contract languages that covers financial contract languages with a formal semantics, including Marlowe and CSL. `paper`

## Lean 4

### Mathematical finance and economics

- [A Formally Verified Library of Mathematical Finance in Lean 4](https://arxiv.org/abs/2606.01356) - Paper describing mathfinlib, including option pricing as expected discounted payoff, change of numéraire and replication in the Brownian market. `Lean 4` `paper`
- [lean-stochastic-calculus](https://github.com/savarin/lean-stochastic-calculus) - Lean 4 development against Mathlib that builds the Itô integral, proves a predictable Girsanov theorem and derives the Black–Scholes price of a European call. `Lean 4`
- [LeanEconomics](https://github.com/LeanEconomics/LeanEconomics) - Economic theory formalised in Lean 4 against Mathlib, including uniqueness of the stationary equilibrium interest rate in Aiyagari (1994) at its log calibration and convergence of the bisection used to compute it. `Lean 4`
- [mathfinlib](https://github.com/formal-applied-math/mathfinlib) - Lean 4 library on Mathlib covering stochastic calculus, no-arbitrage theory, derivative pricing, fixed income, portfolio theory and risk measures. `Lean 4`
- [The Fundamental Theorem of Asset Pricing, Formalized in Lean 4](https://arxiv.org/abs/2606.28990) - Paper proving the fundamental theorem of asset pricing for finite-state multi-period markets and for one-period markets on a general probability space. `Lean 4` `paper`

### Markets and DeFi

- [Certifying optimal MEV strategies with Lean](https://arxiv.org/abs/2510.14480) - Paper giving a Lean formalisation of maximal extractable value and machine-checked upper bounds on what an adversary can extract from DeFi protocols ([code](https://github.com/r-marche/MEV-formal)). `Lean 4` `paper`
- [lean4-amm](https://github.com/dpusceddu/lean4-amm) - Lean 4 formalisation of constant-product automated market makers, proving that a trader's gain is maximised by aligning the pool's exchange rate with the oracle price ([paper](https://arxiv.org/abs/2402.06064)). `Lean 4`
- [lean4-amm-fees](https://github.com/Mamboleano/lean4-amm-fees) - Extension of lean4-amm to automated market makers with trading fees ([paper](https://arxiv.org/abs/2602.00101)). `Lean 4`

### Regulation

- [carveout](https://github.com/esploro-group/carveout) - Fail-closed checks of actions against hash-pinned regulatory provisions (MiCA, UK FSMA/FCA, US SEC), with decisions optionally exported to Lean 4 and checked by the kernel (maintained by the list authors). `Lean 4`
- [lexcore](https://github.com/esploro-group/lexcore) - Financial regulation formalised in Lean 4, with each provision pinned to its verbatim source text and SHA-256 hash and kernel-checked proofs about it (maintained by the list authors). `Lean 4`

### Foundations used by the projects above

These are general-purpose; they are listed because the finance work above builds on them.

- [A Formalization of Doob's Martingale Convergence Theorems in mathlib](https://arxiv.org/abs/2212.05578) - Paper describing the martingale convergence theorems now in Mathlib. `Lean` `paper`
- [brownian-motion](https://github.com/RemyDegenne/brownian-motion) - Construction of Brownian motion in Lean 4, used by mathfinlib. `Lean 4`
- [Lean 4](https://github.com/leanprover/lean4) - Programming language and theorem prover whose small kernel re-checks every proof. `Lean 4`
- [Mathlib](https://github.com/leanprover-community/mathlib4) - Community mathematics library for Lean 4, including measure theory, probability, conditional expectation and stochastic processes. `Lean 4`
- [Mathlib martingales](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Probability/Martingale/Basic.html) - Mathlib's definitions of martingales, submartingales and supermartingales with respect to a filtration. `Lean 4`

## Financial contract languages

- [Certified Compilation of Financial Contracts](https://arxiv.org/abs/2108.03076) - Annenkov and Elsman's PPDP 2018 paper on compiling multi-party contracts to payoff expressions with a correctness proof in Coq and extraction to Haskell and Futhark ([code](https://github.com/annenkov/contracts)). `Coq` `paper`
- [Certified Symbolic Management of Financial Multi-party Contracts](http://jberthold.github.io/pdf/ICFP15Contracts-authorversion.pdf) - Bahr, Berthold and Elsman's ICFP 2015 paper giving a cash-flow semantics for contracts in Coq and extracting certified contract analyses to Haskell (author version). `Coq` `paper`
- [Certifying Findel Derivatives for Blockchain](https://arxiv.org/abs/2005.13602) - Coq infrastructure to execute derivatives written in Findel and to prove properties about them ([code](https://github.com/andreiarusoaie/findel-semantics-coq), [Findel language](https://github.com/cryptolu/findel)). `Coq` `paper`
- [HIPERFIT contracts](https://github.com/HIPERFIT/contracts) - Coq implementation and proofs accompanying the ICFP 2015 certified contracts paper, with earlier Haskell and Standard ML prototypes. `Coq`
- [Marlowe](https://github.com/marlowe-lang/marlowe) - Specification of the Marlowe financial contract language, with its semantics and proofs in [Isabelle/HOL](https://github.com/marlowe-lang/marlowe/tree/master/isabelle). `Isabelle`
- [Marlowe: implementing and analysing financial contracts on blockchain](https://fc20.ifca.ai/wtsc/WTSC2020/WTSC20_paper_18.pdf) - WTSC 2020 paper describing Marlowe on Cardano and its Isabelle proofs, including conservation of money. `Isabelle` `paper`

## Trading systems and market mechanisms

- [Auction Theory Toolbox](https://github.com/formare/auctions) - Isabelle formalisations of auction theory from the ForMaRE project, including Vickrey's theorem. `Isabelle`
- [CME MDP model](https://github.com/imandra-ai/cme-mdp) - Imandra model of a client of the CME Group Market Data Platform feed, including recovery from lost packets. `Imandra`
- [Double Auctions: Formalization and Automated Checkers](https://arxiv.org/abs/2410.18751) - Coq formalisation of fair and uniform double auction matching, with extracted OCaml and Haskell checkers for exchange trade logs ([code](https://github.com/ganitsutra/DoubleAuctions)). `Coq` `paper`
- [Efficient and Verified Continuous Double Auctions](https://arxiv.org/abs/2412.08624) - Paper giving a verified O(n log n) continuous double auction implementation extracted to OCaml, usable as a checker for exchange trade logs. `Coq` `paper`
- [FIX engine model](https://github.com/imandra-ai/fix-engine) - Executable formal model of an administrative-level FIX engine in Imandra, with verified statements derived from the FIX specification. `Imandra`
- [Formally Verified Trades in Financial Markets](https://arxiv.org/abs/2007.10805) - Coq correctness proofs for uniform-price and maximum-matching double auction algorithms used by exchanges ([code](https://github.com/suneel-sarswat/auction)). `Coq` `paper`
- [Imandra CodeLogician](https://arxiv.org/abs/2601.11840) - Paper on an agent that builds formal models for the ImandraX reasoning engine, with worked examples on a trading venue's order ranking and pricing logic. `Imandra` `paper`
- [Proving soundness of combinatorial Vickrey auctions and generating verified executable code](https://arxiv.org/abs/1308.1779) - Paper verifying the combinatorial Vickrey–Clarke–Groves mechanism in Isabelle/HOL and generating executable code from it. `Isabelle` `paper`
- [The Design and Regulation of Exchanges: A Formal Approach](https://arxiv.org/abs/2210.05447) - FSTTCS 2022 paper formalising continuous double auctions and deriving a checker for exchange trade logs ([code](https://github.com/suneel-sarswat/cda)). `Coq` `paper`
- [The Imandra Automated Reasoning System](https://arxiv.org/abs/2004.10263) - System description of Imandra, a reasoning system for programs in a subset of OCaml that has been applied to financial infrastructure. `Imandra` `paper`
- [VCG - Combinatorial Vickrey-Clarke-Groves Auctions](https://isa-afp.org/entries/Vickrey_Clarke_Groves.html) - Archive of Formal Proofs entry formalising VCG auctions with tie-breaking and extracting Scala code. `Isabelle`
- [Verified Double Sided Auctions for Financial Markets](https://arxiv.org/abs/2104.08437) - Coq formalisation of double auctions with multiple quantities, with uniqueness theorems for checking an exchange's output against a verified program ([code](https://github.com/suneel-sarswat/dsam)). `Coq` `paper`

## Payments, ledgers and settlement

- [EMVerify](https://github.com/EMVrace/EMVerify) - Tamarin model of the EMV card payment protocol, used to find two attacks and verify fixes in "The EMV Standard: Break, Fix, Verify" ([paper](https://arxiv.org/abs/2006.08249)). `Tamarin`
- [Experiences with QuickCheck: Testing the Hard Stuff and Staying Sane](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quviq-testing.pdf) - Hughes's account of stateful property-based testing, including the race conditions it found in the database storage used by Klarna's invoicing system. `QuickCheck` `paper`
- [nyxsynth-pqc-x402-bench](https://github.com/NyxSynth/nyxsynth-pqc-x402-bench) - Zero-dependency Go 1.27 NIST FIPS 203 ML-KEM-768 and FIPS 204 ML-DSA-65 HTTP 402 agent payment verifier and benchmark harness paired with a TLA+ audit surface for mandate and settlement invariants. `TLA+`
- [payment-channel-tla](https://github.com/kit-dsn/payment-channel-tla) - TLA+ specification of Lightning Network payment channels, model-checked for their security property ([paper](https://arxiv.org/abs/2307.02342)). `TLA+`
- [Voucher transaction system](https://github.com/tlaplus/Examples/tree/master/specifications/byihive) - TLA+ specifications of issuing, transferring, redeeming and cancelling vouchers as described in RFC 3506, with a TLAPS proof for the voucher life cycle. `TLA+`

## Regulation, tax and benefits

See also [carveout](https://github.com/esploro-group/carveout) and [lexcore](https://github.com/esploro-group/lexcore) under [Lean 4](#regulation).

- [A Modern Compiler for the French Tax Code](https://arxiv.org/abs/2011.07966) - CC 2021 paper giving an operational semantics for the M language used to compute French income tax ([code](https://github.com/MLanguage/mlang)). `paper`
- [Catala](https://github.com/CatalaLang/catala) - Programming language for translating statutes such as tax and benefits law into executable code, with a formal semantics based on a default calculus. `Catala`
- [catala-examples](https://github.com/CatalaLang/catala-examples) - Collection of statutes written in Catala. `Catala`
- [Catala: A Programming Language for the Law](https://arxiv.org/abs/2103.03198) - ICFP 2021 paper presenting Catala's formal semantics, applied to US tax section 121 and French family benefits. `Catala` `paper`

## DeFi and smart contracts

A short selection; [Related lists](#related-lists) has fuller DeFi coverage.

- [Certora Examples](https://github.com/Certora/Examples) - Example Certora specifications, including a DeFi folder and real bugs found. `CVL`
- [Certora Prover](https://github.com/Certora/CertoraProver) - Automated verifier for smart contracts on EVM chains, Solana and Stellar, with specifications in the Certora Verification Language. `CVL`
- [ConCert](https://github.com/AU-COBRA/ConCert) - Rocq framework for smart contract verification, with verified examples including escrow, crowdfunding, token standards and the Dexter exchange. `Coq`
- [dafny-sc-fmics](https://github.com/Consensys/dafny-sc-fmics) - Token and simplified auction contracts specified and verified in Dafny ([paper](https://arxiv.org/abs/2208.02920)). `Dafny`
- [rocq-of-solidity](https://github.com/formal-land/rocq-of-solidity) - Tool that translates Solidity smart contracts to Rocq so their behaviour can be proved. `Coq`
- [SMTChecker](https://docs.soliditylang.org/en/latest/smtchecker.html) - Model checker built into the Solidity compiler that checks assertions and overflow conditions. `Solidity`
- [Solana formal verification: a case study](https://osec.io/blog/formally-verifying-solana-programs/) - Write-up of using the Kani model checker to verify invariants of a Solana multisig wallet program. `Kani` `Rust`
- [verified-smart-contracts](https://github.com/runtimeverification/verified-smart-contracts) - Smart contracts verified with the K framework, including ERC20 tokens, Uniswap and the Ethereum deposit contract. `K`

## Venues

- [Financial Cryptography and Data Security](https://ifca.ai/) - Conference series whose workshops, including WTSC, have published Findel and Marlowe.
- [FMBC](https://fmbc.gitlab.io/2026/) - International Workshop on Formal Methods for Blockchains, held yearly since 2019 ([proceedings](https://drops.dagstuhl.de/entities/conference/FMBC)).

## Related lists

- [Awesome Coq](https://github.com/rocq-community/awesome-coq) - Coq libraries, tools and verification projects.
- [awesome-formal-verification](https://github.com/ElNiak/awesome-formal-verification) - General formal verification tools and resources.
- [awesome-lean-programming](https://github.com/saviorand/awesome-lean-programming) - Lean 4 libraries and tools for programmers.
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Libraries and resources for quantitative finance.
- [Ethereum formal verification overview](https://github.com/leonardoalt/ethereum_formal_verification_overview) - Formal verification projects in the Ethereum ecosystem.
- [Lean community](https://leanprover-community.github.io/) - Lean and Mathlib documentation, learning resources and community links.
- [TLA+ Examples](https://github.com/tlaplus/Examples) - Collection of TLA+ specifications.

## Contributing

Suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: an entry must apply a formal method to a finance problem.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
