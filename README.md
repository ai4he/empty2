# SPARC: Self-Play Adaptive Reasoning with Continual Evolution

## A Novel Integrated Pipeline for Automated Theorem Discovery

---

## Overview

SPARC is a proposed framework for automated mathematical theorem discovery that integrates the most successful approaches from recent LLM-based mathematical discovery research. Based on a systematic analysis of 33 studies from the literature review on "Mathematical Scientific Discovery Using Large Language Models," SPARC combines:

1. **Self-play curriculum learning** (from STP) - Optimal difficulty progression
2. **Evolutionary proof strategy search** (from FunSearch/AlphaEvolve) - Creative exploration
3. **Template-guided conjecture generation** (from Lemmanaid) - Structured search
4. **Continual knowledge evolution** (from CoEvo/LEGO-Prover) - Persistent learning
5. **Reasoning-guided generation** (from CPro1/DeepSeek-V2) - Principled decomposition
6. **Sample-efficient optimization** (from ShinkaEvolve) - Practical scalability

## Key Innovation

The core insight is that existing approaches address different aspects of theorem discovery but remain siloed:

| Approach | Strength | Gap SPARC Addresses |
|----------|----------|---------------------|
| STP | Optimal curriculum via self-play | No strategy evolution |
| FunSearch | Creative evolutionary search | No formal verification loop |
| LEGO-Prover | Reusable skill library | No conjecture generation |
| Lemmanaid | Structured templates | Templates don't evolve |
| DeepSeek-V2 | Principled decomposition | No self-play curriculum |
| ShinkaEvolve | 150x sample efficiency | Not applied to formal math |

SPARC integrates all these components into a unified framework where:
- **Evolutionary search operates over proof strategies** (not just programs)
- **Self-play generates an adaptive curriculum** of theorem targets
- **A growing knowledge library enables continual improvement**
- **Formal verification provides ground-truth feedback**

## Repository Contents

```
.
├── README.md                           # This file
├── SPARC_theorem_discovery_pipeline.md # Full pipeline design document
├── SPARC_validation_analysis.md        # Validation and risk analysis
├── SPARC_implementation_spec.md        # Implementation specification
```

## Expected Performance

Based on component performance from source papers:

| Benchmark | Current SOTA | Expected SPARC |
|-----------|--------------|----------------|
| miniF2F-test | 88.9% (DeepSeek-V2) | 90-92% |
| LeanWorkbook | 28.5% (STP) | 32-35% |
| ProofNet | 37.1% (DeepSeek-V2) | 40-42% |

## Architecture

```
+------------------------------------------------------------------+
|                      SPARC FRAMEWORK                              |
+------------------------------------------------------------------+
|  +---------------+     +------------------+     +---------------+ |
|  |   CONJECTURER |<--->|   CURRICULUM     |<--->|    PROVER     | |
|  |    MODULE     |     |    CONTROLLER    |     |    MODULE     | |
|  +---------------+     +------------------+     +---------------+ |
|         |                      ^                       |          |
|         v                      |                       v          |
|  +---------------+     +------------------+     +---------------+ |
|  |   TEMPLATE    |     |   KNOWLEDGE      |     | PROOF STRATEGY| |
|  |   GENERATOR   |     |   LIBRARY        |     |   EVOLVER     | |
|  +---------------+     +------------------+     +---------------+ |
|         |                      ^                       |          |
|         v                      |                       v          |
|  +---------------+     +------------------+     +---------------+ |
|  |   REASONING   |     |   LEAN 4         |     | MULTI-LLM     | |
|  |   ENGINE      |     |   VERIFIER       |     | ORCHESTRATOR  | |
|  +---------------+     +------------------+     +---------------+ |
+------------------------------------------------------------------+
```

## Key Components

### 1. Self-Play Curriculum Controller
Generates conjectures at the optimal "barely provable" difficulty (pass rate 0-25%), following STP's insight that this regime provides maximum learning signal.

### 2. Proof Strategy Evolution
Evolves proof approaches (decomposition patterns, tactic preferences, retrieval strategies) using FunSearch-style evolutionary search with novelty rejection sampling from ShinkaEvolve.

### 3. Template-Guided Generation
Extracts abstract templates from proven theorems (following Lemmanaid) and evolves them alongside the population.

### 4. Knowledge Library
Maintains a growing collection of verified theorems, proof strategies, and templates with embedding-based retrieval (combining LEGO-Prover and CoEvo approaches).

### 5. Multi-LLM Orchestration
Routes tasks to optimal models using UCB1 bandit selection (following ShinkaEvolve), with specialized models for conjecture generation, proof search, and strategy evolution.

### 6. Formal Verification Loop
Lean 4 verification provides fine-grained feedback that guides both evolution and curriculum adaptation.

## Validation

The approach is validated through:

1. **Theoretical analysis** - Each component is backed by published results
2. **Synergy analysis** - Component interactions are positive-sum
3. **Failure mode analysis** - Risks are identified with mitigations
4. **Ablation study design** - Each component's contribution can be isolated
5. **Baseline comparisons** - SPARC is theoretically at least as expressive as each individual approach

See `SPARC_validation_analysis.md` for detailed analysis.

## Implementation Roadmap

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| Phase 1: Infrastructure | 2 months | Lean interface, knowledge library |
| Phase 2: Components | 2 months | All components integrated |
| Phase 3: Training | 2 months | Initial benchmark results |
| Phase 4: Optimization | 2 months | SOTA performance |

## References

Key papers integrated into SPARC:

1. **FunSearch** (Nature 2024) - Evolutionary program search
2. **STP** (ICML 2025) - Self-play theorem provers
3. **LEGO-Prover** (ICLR 2024) - Growing skill libraries
4. **AlphaEvolve** (arXiv 2025) - Multi-LLM evolutionary coding
5. **Lemmanaid** (arXiv 2025) - Neuro-symbolic lemma conjecturing
6. **ShinkaEvolve** (arXiv 2025) - Sample-efficient evolution
7. **CoEvo** (AAAI 2026) - Continual symbolic evolution
8. **CPro1** (arXiv 2025) - Reasoning model integration
9. **DeepSeek-Prover-V2** (arXiv 2025) - Subgoal decomposition
10. **Skip-tree** (ICLR 2021) - Specialized mathematical pretraining

---

**Note**: This proposal is based on analysis of the literature as of January 2026. The field is rapidly evolving, and newer approaches may supersede some of the techniques described here.
