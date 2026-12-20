# LASTRO — From Learning to Proof

**LASTRO** is capability-verification infrastructure. It turns observable work into **auditable evidence of competency**. AI interprets the evidence, but never decides alone: independent mechanisms and human adjudication produce a bounded competency state, and that state is anchored on **Solana** as a public proof.

Built by a team in one month for the **Colosseum hackathon** (Solana ecosystem, Superteam track).

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?logo=solana&logoColor=white)

## What this repository contains

This repository holds the **LASTRO Identity v0.1 frontend**, the product interface for the verification workflow:

| View | What it shows |
|---|---|
| **Competency Trails** | Defined capabilities and each person's current bounded state |
| **Evidence Pipeline** | How submitted work becomes evidence, with source, content hash and ingestion timestamp |
| **Independent Verification** | Deterministic criteria, AI interpretation and evidence integrity checks, with consensus or conflict |
| **Human Adjudication** | How conflicts between mechanisms are resolved by people |
| **Attestation Queue** | Final review before a state is attested and anchored on-chain |

All records in the interface are **synthetic demo data**.

## Design principles

- **AI interprets, never decides.** LLM output is one signal among independent mechanisms.
- **Evidence over claims.** Every competency state traces back to artifacts and content hashes.
- **Public proof anchor.** Attestations are anchored on Solana, so third parties can verify them.
- **Insufficient evidence is a valid outcome.** The system does not force a verdict.

## Running locally

```bash
cd lastro-identidade-v0.1
pnpm install
pnpm dev          # http://localhost:3000
```

Requires Node.js 20+ and pnpm.

## Repository layout

```
lastro-identidade-v0.1/
├── app/            # Next.js App Router pages and styles
├── components/     # UI components (shadcn/ui based) and language switcher
├── lib/            # Utilities
└── public/         # Icons and brand assets
```

## Related

- Research, case studies and the verification model: [`learning-competency-mvp`](https://github.com/JpFernandes77/learning-competency-mvp)
