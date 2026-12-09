<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
RELIABILITY-WITNESS — repository foundation
-->

<p align="center">
  <img src="docs/assets/reliability-witness_header.png" width="1280" alt="Reliability Witness: Observed fabric errors and drift within declared exposure limits">
</p>

# Reliability Witness

[![Repository correctness](https://github.com/anulum/reliability-witness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/reliability-witness/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/reliability-witness)](https://api.reuse.software/info/github.com/anulum/reliability-witness)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17625/badge)](https://www.bestpractices.dev/projects/17625)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24985422.svg)](https://doi.org/10.5281/zenodo.24985422)

Reliability Witness is being built for source-bound laboratory observation of stochastic-computing and spiking designs: committed device exposure, observed event classes, voter interventions, recorded conditions and explicitly qualified rate bounds. This checkout contains repository validation tooling and documentation. Full foundation qualification is in progress. There is no installed reliability-analysis package, soak runner, public reliability-analysis command or qualified reliability report.

Reliability Witness is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

## Boundary

Reliability Witness owns laboratory observation orchestration, durable joint event and coverage records, independent accounting, statistical analysis and reports. SC-NeuroCore owns measured designs and mitigation. Loop Timing Witness and target adapters supply admitted instrumentation and timebase. Evidence Manifest Toolkit supplies shared evidence operations. Flight Recorder owns field attestation; Studio renders existing results.

Conditions are recorded, not controlled. No thermal chamber, radiation beam, hardware run, safety certification or population silent-error guarantee is claimed. Model-level resilience simulation is complementary to physical observation.

## Current tooling

Seven repository controls inspect metadata, source attribution, workflows, dependency alignment, native documentation, inventory and preflight orchestration. Native-tool bootstrap checks selected executable and licence bytes. Domain capabilities, claims and qualified formats remain empty at architecture-only maturity.

Use the exact environment in [Contributing](CONTRIBUTING.md). Named commands are make metadata, make source-provenance, make workflows, make dependencies, make docs, make inventory and make licence. Full CI/preflight belongs in CI or an explicitly admitted pre-push environment. See [Validation](VALIDATION.md).

## Intended evidence

A report will retain prior complete workload, devices, observer and clock, committed exposure, gaps, event classification, stopping and inference assumptions, numerical uncertainty, conditions and any declared budget. Zero observed events can support a qualified upper bound under admitted assumptions; they never establish a zero underlying rate.

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff). No released domain package, actual soak, numerical guarantee, physical result or hosted service is claimed.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation
The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
