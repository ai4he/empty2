# SPARC: Self-Play Adaptive Reasoning with Continual Evolution

## A Novel Integrated Pipeline for Theorem Discovery

**Version 1.0 - January 2026**

---

## Executive Summary

This document proposes SPARC (Self-Play Adaptive Reasoning with Continual Evolution), a novel integrated pipeline for automated theorem discovery that synthesizes the most successful components from recent advances in LLM-based mathematical discovery. SPARC combines:

1. **Self-play curriculum learning** (from STP) for optimal difficulty progression
2. **Evolutionary proof strategy search** (from FunSearch/AlphaEvolve) for creative exploration
3. **Template-guided conjecture generation** (from Lemmanaid) for structured search
4. **Continual knowledge evolution** (from CoEvo/LEGO-Prover) for persistent learning
5. **Reasoning-guided generation** (from CPro1/DeepSeek-V2) for principled decomposition
6. **Sample-efficient optimization** (from ShinkaEvolve) for practical scalability

The key innovation is the **hierarchical integration** of these components, where evolutionary search operates over proof strategies while self-play generates an adaptive curriculum of theorem targets, all unified by a growing knowledge library that enables continual improvement.

---

## 1. Motivation and Gap Analysis

### 1.1 Current State-of-the-Art

Our analysis of 33 studies from the systematic literature review reveals eight distinct paradigms:

| Paradigm | Key Systems | Strengths | Limitations |
|----------|-------------|-----------|-------------|
| Evolutionary Search | FunSearch, AlphaEvolve | Creative exploration, SOTA discoveries | High computational cost, no formal verification |
| Self-Play | STP | Optimal curriculum, dense training signal | No evolutionary exploration of strategies |
| Skill Libraries | LEGO-Prover | Reusable knowledge | Limited to proof completion, no conjecture generation |
| Neuro-Symbolic | Lemmanaid | Structured search, type safety | Template-limited, no evolution |
| Continual Learning | CoEvo | Persistent knowledge | Not integrated with formal verification |
| Reasoning Models | CPro1, DeepSeek-V2 | Principled decomposition | No self-play, no evolutionary search |
| Sample-Efficient | ShinkaEvolve | 150x sample efficiency | Not applied to theorem proving |
| Specialized Pretraining | Skip-tree | Better AST understanding | Limited downstream integration |

### 1.2 Critical Gaps Identified

**Gap 1: No integration of self-play curriculum with evolutionary search**
- STP achieves 2x improvement via curriculum but uses fixed proof strategies
- FunSearch achieves SOTA discoveries via evolution but without curriculum

**Gap 2: Evolutionary methods lack formal verification integration**
- FunSearch/AlphaEvolve use problem-specific evaluators
- Formal verification (Lean 4) could provide richer, more generalizable feedback

**Gap 3: Skill libraries are disconnected from conjecture generation**
- LEGO-Prover accumulates skills during proof search
- Skills could inform conjecture generation for better coherence

**Gap 4: Sample efficiency innovations not applied to formal mathematics**
- ShinkaEvolve achieves 150x efficiency gain on programming tasks
- Novelty rejection and bandit-based selection untested in theorem proving

**Gap 5: Reasoning model decomposition not combined with evolution**
- DeepSeek-V2's subgoal decomposition is powerful but static
- Evolutionary search could discover novel decomposition strategies

---

## 2. SPARC Architecture Overview

### 2.1 High-Level Architecture

```
+------------------------------------------------------------------+
|                      SPARC FRAMEWORK                              |
+------------------------------------------------------------------+
|                                                                   |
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
|                                                                   |
+------------------------------------------------------------------+
```

### 2.2 Core Components

#### Component 1: Conjecturer Module
- **Function**: Generate theorem candidates at optimal difficulty
- **Innovation**: Self-play targeting "barely provable" conjectures (inspired by STP)
- **Input**: Seed theorems, skill library, template library
- **Output**: Conjecture candidates with estimated difficulty

#### Component 2: Template Generator
- **Function**: Extract and instantiate theorem templates (inspired by Lemmanaid)
- **Innovation**: Templates evolve via population-based search
- **Input**: Successful conjectures, mathematical domain context
- **Output**: Abstract templates + instantiation candidates

#### Component 3: Reasoning Engine
- **Function**: Chain-of-thought decomposition before generation (inspired by CPro1/DeepSeek-V2)
- **Innovation**: Reasoning strategies themselves evolve
- **Input**: Conjecture, proof goal, skill library
- **Output**: Subgoal decomposition, proof sketch

#### Component 4: Prover Module
- **Function**: Complete formal proofs in Lean 4
- **Innovation**: Uses retrieved skills and evolved proof strategies
- **Input**: Conjecture, decomposition, relevant skills
- **Output**: Proof attempt, verification result

#### Component 5: Proof Strategy Evolver
- **Function**: Evolutionary search over proof approaches (inspired by FunSearch)
- **Innovation**: Evolves strategies, not just programs
- **Input**: Population of strategies, fitness feedback
- **Output**: Improved strategy population

#### Component 6: Multi-LLM Orchestrator
- **Function**: Route tasks to optimal models (inspired by ShinkaEvolve/AlphaEvolve)
- **Innovation**: Bandit-based selection for conjecture vs proof tasks
- **Input**: Task type, historical performance
- **Output**: Model selection, resource allocation

#### Component 7: Knowledge Library
- **Function**: Persistent storage of skills, strategies, templates (inspired by CoEvo/LEGO-Prover)
- **Innovation**: Multi-representation + idea clustering
- **Input**: Verified theorems, successful strategies
- **Output**: Retrieved knowledge for generation

#### Component 8: Curriculum Controller
- **Function**: Manage difficulty progression (inspired by STP)
- **Innovation**: Joint optimization of conjecture and prover difficulty
- **Input**: Pass rates, skill growth, conjecture novelty
- **Output**: Difficulty targets, training priorities

#### Component 9: Lean 4 Verifier
- **Function**: Formal verification with fine-grained feedback
- **Innovation**: Error-guided evolution (not just pass/fail)
- **Input**: Proof attempts
- **Output**: Verification result, error messages, partial progress

---

## 3. Detailed Algorithm Design

### 3.1 Main Training Loop

```
Algorithm SPARC-Train

Input:
  - Seed theorems T_seed (from Mathlib)
  - Base models M_conj, M_prove, M_reason
  - Initial skill library L_0

Output:
  - Trained models with expanded knowledge library

1. Initialize:
   - Knowledge library L = L_0
   - Template library T = extract_templates(T_seed)
   - Proof strategy population S = initialize_strategies()
   - Curriculum state C = {target_difficulty: 0.15}

2. For iteration i = 1 to N_iterations:

   // Phase 1: Conjecture Generation (Self-Play)
   3. sample seeds = sample_from_library(L, k=100)
   4. For each seed in seeds:
      5. templates = retrieve_templates(T, seed)
      6. reasoning = M_reason.decompose(seed, templates)
      7. conjectures = M_conj.generate(seed, templates, reasoning)
      8. Filter conjectures by type-checking (Lean 4)

   // Phase 2: Proof Attempts with Strategy Population
   9. For each conjecture c in filtered_conjectures:
      10. For each strategy s in top_k(S, fitness):
          11. skills = retrieve_skills(L, c, s)
          12. decomposition = s.apply_decomposition(c)
          13. proof = M_prove.attempt(c, decomposition, skills)
          14. result = lean4_verify(proof)
          15. Update strategy fitness: fitness(s) += reward(result)

   // Phase 3: Curriculum Update (STP-style)
   16. pass_rate = compute_pass_rate(conjectures, results)
   17. Select "barely provable" conjectures: 0 < pass_rate(c) <= 0.25
   18. Update curriculum target based on prover improvement

   // Phase 4: Strategy Evolution (FunSearch-style)
   19. parent_strategies = sample_by_fitness(S)
   20. For m = 1 to M_mutations:
       21. mutated = M_orchestrate.select_model().mutate(parent_strategies)
       22. If novelty_check(mutated, S):  // ShinkaEvolve novelty filter
           23. Add mutated to S
   24. Prune low-fitness strategies from S

   // Phase 5: Knowledge Library Update (CoEvo-style)
   25. For each verified proof (c, p):
       26. Add theorem c to skill library L
       27. Extract proof heuristics and add to L
       28. Update template library T with abstraction(c)
       29. Cluster and summarize new knowledge

   // Phase 6: Model Update
   30. Train M_conj on barely_provable conjectures
   31. Train M_prove on verified proofs
   32. Update M_orchestrate bandit weights

3. Return trained models, expanded L, evolved S
```

### 3.2 Barely Provable Curriculum (from STP)

The key insight from STP is that conjectures with pass rate in (0, 0.25] provide optimal training signal:
- Pass rate = 0: Too hard, no learning signal
- Pass rate in (0, 0.25]: "Barely provable" - optimal difficulty
- Pass rate > 0.25: Too easy, minimal learning value

SPARC extends this with **dynamic difficulty targeting**:

```
Algorithm Curriculum-Controller

Input:
  - Recent conjecture results R = {(c_i, pass_rate_i)}
  - Prover improvement rate r_improve
  - Target difficulty range [d_min, d_max] = [0.05, 0.25]

Output:
  - Next iteration difficulty target

1. current_difficulty = mean(pass_rate for (c, pass_rate) in R)

2. If r_improve > threshold_fast:
   // Prover improving quickly, increase difficulty
   target = max(d_min, current_difficulty - 0.05)

3. Elif r_improve < threshold_slow:
   // Prover struggling, decrease difficulty
   target = min(d_max, current_difficulty + 0.05)

4. Else:
   // Maintain current difficulty
   target = current_difficulty

5. Adjust conjecture generator temperature based on target

6. Return target
```

### 3.3 Proof Strategy Evolution (from FunSearch)

SPARC evolves **proof strategies** rather than just programs. A strategy is a structured approach to proving theorems:

```python
class ProofStrategy:
    """A proof strategy that can be evolved"""

    def __init__(self):
        self.decomposition_pattern: str  # e.g., "induction_on_first_arg"
        self.tactic_preferences: List[str]  # ordered tactic preferences
        self.skill_retrieval_query: str  # how to query skill library
        self.subgoal_template: str  # template for subgoal formulation
        self.search_depth: int  # max proof search depth

    def apply_decomposition(self, conjecture: str) -> List[str]:
        """Decompose conjecture into subgoals"""
        ...

    def get_tactic_order(self, goal_state: str) -> List[str]:
        """Return prioritized tactics for current goal"""
        ...
```

**Evolution operators** (LLM-based mutation):

1. **Tactic Reordering**: Swap or reprioritize tactics
2. **Decomposition Modification**: Change how subgoals are formed
3. **Retrieval Query Evolution**: Modify skill retrieval strategies
4. **Strategy Crossover**: Combine elements from two parent strategies

### 3.4 Template-Guided Exploration (from Lemmanaid)

Templates provide structured conjecture generation:

```
Template Extraction:

Input: Proven theorem "(a + b) + c = a + (b + c)"
Output: Template "?op (?op x y) z = ?op x (?op y z)"

Template Instantiation:

Input: Template "?op (?op x y) z = ?op x (?op y z)"
       Candidates: [+, *, ++, ∘]
Output: Conjectures for each valid type-compatible instantiation
```

SPARC extends this with **template evolution**:
- Templates that lead to successful conjectures are retained
- Templates are abstracted/generalized over time
- New templates emerge from verified theorem patterns

### 3.5 Multi-LLM Orchestration (from ShinkaEvolve/AlphaEvolve)

Use UCB1 bandit for model selection:

```
Algorithm Model-Selection

Input:
  - Task type t ∈ {conjecture, decomposition, proof, mutation}
  - Model pool M = {m_1, ..., m_k}
  - Historical rewards R_i for each model
  - Visit counts N_i for each model

Output:
  - Selected model m*

1. For each model m_i:
   UCB_i = mean(R_i) + c * sqrt(log(N_total) / N_i)

2. Select m* = argmax_i UCB_i

3. Return m*
```

**Model specialization**:
- Flash models (Gemini Flash, DeepSeek-V3): Breadth-first conjecture exploration
- Strong models (Opus, Gemini Pro): Deep proof search
- Code models (DeepSeek-Coder): Strategy evolution
- Math models (DeepSeek-Prover-V2): Formal proof completion

### 3.6 Knowledge Library Architecture (from CoEvo/LEGO-Prover)

Multi-representation storage:

```
Knowledge Entry:
{
  "id": "thm_12345",
  "lean_code": "theorem assoc_add : ∀ a b c, (a + b) + c = a + (b + c) := ...",
  "natural_language": "Addition is associative",
  "template": "?op (?op x y) z = ?op x (?op y z)",
  "proof_strategy": "induction_on_first_arg",
  "useful_tactics": ["ring", "simp", "linarith"],
  "domain": "algebra.group_theory",
  "difficulty": 0.3,
  "dependencies": ["add_comm", "add_zero"],
  "embedding": [0.12, -0.34, ...],
  "cluster_id": 7
}
```

**Clustering and retrieval**:
- Semantic clustering via DBSCAN on embeddings
- Retrieval by similarity to current goal
- Cluster-based exploration for diversity

---

## 4. Validation Against Known Results

### 4.1 Expected Performance on Existing Benchmarks

Based on component performance from source papers:

| Benchmark | Current SOTA | Expected SPARC | Justification |
|-----------|--------------|----------------|---------------|
| miniF2F-test | 88.9% (DeepSeek-V2) | 90-92% | Self-play curriculum + skill library |
| LeanWorkbook | 28.5% (STP) | 32-35% | Strategy evolution + continual learning |
| ProofNet | 37.1% (DeepSeek-V2) | 40-42% | Template guidance + multi-LLM |

### 4.2 Addressing Known Limitations

**Computational Cost**: ShinkaEvolve achieves 150x sample efficiency. SPARC targets 50-100x improvement over FunSearch via:
- Novelty rejection (avoid redundant exploration)
- Curriculum (focus compute on optimal difficulty)
- Skill reuse (don't reprove known results)

**Domain Specificity**: CoEvo's continual learning enables cross-domain transfer. SPARC's template abstraction further enables:
- Templates learned in algebra can instantiate in analysis
- Proof strategies generalize across domains

**Quality vs Quantity**: STP's barely-provable filter ensures quality. SPARC adds:
- Template-guided generation (structured, not random)
- Skill relevance filtering (useful, not trivial)

**Interpretability**: Multi-representation storage enables:
- Natural language explanations alongside formal proofs
- Strategy descriptions explain why proofs work

### 4.3 Novel Capability Analysis

SPARC enables capabilities not present in any individual component:

1. **Evolutionary theorem discovery with formal verification**
   - FunSearch discovers but doesn't formally verify
   - SPARC discovers formally verified theorems

2. **Self-play over proof strategies**
   - STP has self-play over theorems
   - SPARC has self-play over both theorems AND strategies

3. **Template-guided evolutionary exploration**
   - Lemmanaid templates are static
   - SPARC templates evolve with the population

4. **Multi-model continual learning**
   - CoEvo uses single model
   - SPARC learns which model excels at which task

---

## 5. Implementation Roadmap

### Phase 1: Core Infrastructure (Months 1-2)
- Set up Lean 4 verification infrastructure
- Implement knowledge library with embedding-based retrieval
- Build basic multi-LLM orchestration

### Phase 2: Component Integration (Months 3-4)
- Integrate STP-style self-play curriculum
- Implement template extraction and instantiation
- Build proof strategy representation and evolution

### Phase 3: Full Pipeline (Months 5-6)
- Connect all components into main training loop
- Implement novelty rejection and bandit selection
- Add reasoning engine with chain-of-thought

### Phase 4: Evaluation and Refinement (Months 7-8)
- Benchmark on miniF2F, LeanWorkbook, ProofNet
- Ablation studies on each component
- Hyperparameter optimization

---

## 6. Risk Analysis and Mitigation

### Risk 1: Integration Complexity
- **Mitigation**: Modular design allows independent testing
- **Fallback**: Can deploy components independently

### Risk 2: Computational Requirements
- **Mitigation**: Sample efficiency innovations from ShinkaEvolve
- **Fallback**: Cloud-based scaling for verification

### Risk 3: Self-Play Instability
- **Mitigation**: Curriculum controller prevents difficulty collapse
- **Fallback**: Periodic reset to known difficulty levels

### Risk 4: Template Overfitting
- **Mitigation**: Novelty filtering prevents template redundancy
- **Fallback**: Regular template library pruning

---

## 7. Conclusion

SPARC represents a principled integration of the most successful approaches to LLM-based mathematical discovery. By combining:

- Self-play curriculum learning for optimal training signal
- Evolutionary search for creative strategy exploration
- Template guidance for structured conjecture generation
- Continual learning for persistent knowledge accumulation
- Multi-LLM orchestration for efficient resource allocation
- Formal verification for rigorous correctness

We expect SPARC to achieve significant improvements over current state-of-the-art on standard benchmarks while enabling novel capabilities in automated theorem discovery.

The key insight is that these components are **synergistic**: evolutionary search benefits from curriculum learning, curriculum learning benefits from skill libraries, skill libraries benefit from template structure, and all benefit from formal verification feedback.

---

## References

1. Romera-Paredes et al. "Mathematical discoveries from program search with large language models." Nature, 2024.
2. Dong et al. "STP: Self-play LLM Theorem Provers." ICML, 2025.
3. Xin et al. "LEGO-Prover: Neural Theorem Proving with Growing Libraries." ICLR, 2024.
4. Novikov et al. "AlphaEvolve: A coding agent for scientific discovery." arXiv, 2025.
5. Alhessi et al. "Lemmanaid: Neuro-Symbolic Lemma Conjecturing." arXiv, 2025.
6. Lange et al. "ShinkaEvolve: Open-Ended and Sample-Efficient Program Evolution." arXiv, 2025.
7. Guo et al. "CoEvo: Continual Evolution of Symbolic Solutions." AAAI, 2026.
8. Rosin. "Using Reasoning Models for Combinatorial Design Problems." arXiv, 2025.
9. DeepSeek-AI. "DeepSeek-Prover-V2." arXiv, 2025.
10. Rabe et al. "Mathematical Reasoning via Self-supervised Skip-tree Training." ICLR, 2021.
