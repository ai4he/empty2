# SPARC Validation Analysis

## Critical Examination of the Proposed Approach

This document provides rigorous validation of the SPARC pipeline by analyzing:
1. Theoretical foundations
2. Component interactions
3. Potential failure modes
4. Experimental validation requirements
5. Baseline comparisons

---

## 1. Theoretical Foundation Analysis

### 1.1 Self-Play Curriculum Effectiveness

**Theoretical Basis (from STP)**:
The "barely provable" insight is grounded in curriculum learning theory. Given:
- P(prove|c) = pass rate for conjecture c
- Training signal S(c) ∝ P(prove|c) × (1 - P(prove|c)) × information_content(c)

The optimal training signal occurs when P(prove|c) is in (0, 0.25], because:
- Too easy (P > 0.5): Low information content, prover already knows this
- Too hard (P ≈ 0): Zero gradient, no learning signal
- Barely provable (P ∈ (0, 0.25]): Maximum gradient × meaningful information

**SPARC Extension**:
SPARC extends this to proof strategies. If S_i is a strategy with fitness f_i:
- Training signal for strategy ∝ Δf_i × novelty(S_i)

This creates a **dual curriculum**: conjectures AND strategies evolve together.

**Validation Requirement**: Show that dual curriculum outperforms single curriculum (conjecture-only or strategy-only).

### 1.2 Evolutionary Strategy Search Effectiveness

**Theoretical Basis (from FunSearch)**:
FunSearch demonstrates that searching in program space (P) is more effective than solution space (S) because:
- |P| < |S| (programs are compact representations)
- Programs generalize (one program generates many solutions)
- LLMs have strong priors over programs (code training)

**SPARC Extension**:
SPARC searches over proof strategies, which are even more abstract:
- |Strategies| << |Programs| << |Solutions|
- Strategies generalize across theorems
- Strategies capture mathematical intuition

**Validation Requirement**: Show that strategy-level evolution discovers patterns not found by program-level evolution.

### 1.3 Template Abstraction Benefits

**Theoretical Basis (from Lemmanaid)**:
Templates capture structural patterns:
- Associativity: ?op (?op x y) z = ?op x (?op y z)
- Commutativity: ?op x y = ?op y x
- Distributivity: ?op1 x (?op2 y z) = ?op2 (?op1 x y) (?op1 x z)

Templates enable:
- Type-safe instantiation (symbolic guarantee)
- Cross-domain transfer (same template, different types)
- Efficient search (template space << conjecture space)

**SPARC Extension**:
SPARC evolves templates, allowing discovery of new structural patterns:
- Templates mutate via abstraction/specialization
- Successful templates propagate in the population
- Template fitness = success rate of instantiations

**Validation Requirement**: Show that evolved templates discover patterns not present in seed templates.

---

## 2. Component Interaction Analysis

### 2.1 Positive Interactions (Synergies)

**Synergy 1: Curriculum + Evolution**
- Curriculum provides focused targets for strategy evolution
- Evolution provides diverse strategies for curriculum progression
- Result: Faster convergence than either alone

**Synergy 2: Templates + Skill Library**
- Templates guide conjecture generation toward proven patterns
- Skill library provides tactics for instantiated conjectures
- Result: Higher success rate on generated conjectures

**Synergy 3: Multi-LLM + Verification**
- Different models excel at different tasks (conjecture vs proof)
- Verification provides ground truth for model selection
- Result: Efficient allocation of computational resources

**Synergy 4: Reasoning + Evolution**
- Reasoning provides principled decomposition
- Evolution discovers novel decomposition patterns
- Result: Best of principled and creative approaches

### 2.2 Potential Negative Interactions (Conflicts)

**Conflict 1: Curriculum vs Evolution Timescales**
- Curriculum adapts on timescale T_c (iteration-level)
- Evolution adapts on timescale T_e (generation-level)
- If T_c << T_e: Curriculum changes before strategies adapt
- If T_c >> T_e: Strategies stagnate waiting for curriculum change

**Mitigation**: Synchronize timescales. Update curriculum every N_e evolution generations.

**Conflict 2: Template Rigidity vs Evolutionary Creativity**
- Templates constrain search space
- Evolution benefits from unconstrained exploration
- Overly rigid templates may prevent novel discoveries

**Mitigation**: Maintain template-free population fraction (10-20%). Allow template mutation and abstraction.

**Conflict 3: Skill Library Size vs Retrieval Quality**
- Large library: More reusable knowledge
- Large library: Harder to retrieve relevant skills
- Retrieval errors compound (wrong skill → wrong proof)

**Mitigation**: Clustering + pruning (CoEvo approach). Limit cluster size. Quality-weighted retrieval.

### 2.3 Interaction Validation Matrix

| Component A | Component B | Expected Interaction | Validation Metric |
|-------------|-------------|---------------------|-------------------|
| Curriculum | Evolution | Positive (synergy) | Convergence speed |
| Templates | Skill Library | Positive (synergy) | Proof success rate |
| Multi-LLM | Verification | Positive (synergy) | Compute efficiency |
| Reasoning | Evolution | Positive (synergy) | Strategy novelty |
| Curriculum | Evolution | Negative (timescale) | Stability |
| Templates | Evolution | Negative (rigidity) | Discovery rate |
| Skill Library | Skill Library | Negative (size) | Retrieval precision |

---

## 3. Failure Mode Analysis

### 3.1 Curriculum Collapse

**Description**: Conjecturer generates only easy conjectures, prover stagnates.

**Detection**: Pass rate > 0.5 sustained over multiple iterations.

**Mitigation**:
- Hard lower bound on difficulty target
- Periodically inject hard conjectures from benchmark
- Monitor novelty of generated conjectures

### 3.2 Strategy Population Convergence

**Description**: All strategies become similar, losing diversity.

**Detection**: Pairwise similarity > 0.9 for top strategies.

**Mitigation**:
- Novelty rejection sampling (ShinkaEvolve)
- Island model with migration (FunSearch)
- Diversity bonus in fitness function

### 3.3 Skill Library Pollution

**Description**: Library fills with low-quality or redundant skills.

**Detection**: Skill reuse rate < 5%. Retrieval precision drops.

**Mitigation**:
- Quality threshold for skill addition
- Periodic pruning of unused skills
- Skill usefulness tracking

### 3.4 Template Overfitting

**Description**: Templates become too specific, fail to generalize.

**Detection**: Template instantiation success rate high on training, low on test.

**Mitigation**:
- Regularization toward abstract templates
- Cross-validation on template fitness
- Separate template pools per domain

### 3.5 Multi-LLM Selection Instability

**Description**: Bandit oscillates between models, never exploits.

**Detection**: Model selection entropy high, no clear winner.

**Mitigation**:
- UCB with higher exploitation coefficient
- Task-specific bandits (not global)
- Minimum selection threshold before switching

---

## 4. Experimental Validation Plan

### 4.1 Ablation Studies

Each component should be validated by removal:

| Experiment | Remove | Expected Result | Validates |
|------------|--------|-----------------|-----------|
| A1 | Self-play curriculum | Slower convergence, lower final performance | Curriculum value |
| A2 | Strategy evolution | Fewer novel proofs, stagnation | Evolution value |
| A3 | Template guidance | Lower conjecture quality, more trivial results | Template value |
| A4 | Skill library | Lower proof success rate | Library value |
| A5 | Multi-LLM | Higher compute cost per success | Orchestration value |
| A6 | Reasoning engine | Shallower proofs, missing decomposition | Reasoning value |
| A7 | Novelty rejection | Redundant exploration, wasted compute | Efficiency value |
| A8 | Formal verification | No correctness guarantee (control) | Verification necessity |

### 4.2 Benchmark Experiments

**Benchmark 1: miniF2F-test (488 problems)**
- Current SOTA: 88.9% (DeepSeek-Prover-V2 @ pass@8192)
- Target: 90-92%
- Key metric: Pass@k for various k

**Benchmark 2: LeanWorkbook (57,000 problems)**
- Current SOTA: 28.5% (STP)
- Target: 32-35%
- Key metric: Overall pass rate

**Benchmark 3: ProofNet-test**
- Current SOTA: 37.1% (DeepSeek-Prover-V2)
- Target: 40-42%
- Key metric: Pass rate

**Benchmark 4: Novel theorem discovery (qualitative)**
- Metric: Number of theorems not in Mathlib
- Metric: Usefulness (cited in downstream proofs)
- Metric: Human mathematician evaluation

### 4.3 Efficiency Experiments

| Experiment | Metric | Baseline | Target |
|------------|--------|----------|--------|
| E1 | Samples to SOTA | FunSearch: millions | <100,000 |
| E2 | Compute per success | STP: 51.3B tokens | <20B tokens |
| E3 | Wall-clock time | DeepSeek-V2: days | <24 hours |

### 4.4 Generalization Experiments

| Experiment | Description | Success Criterion |
|------------|-------------|-------------------|
| G1 | Train on algebra, test on analysis | >50% of training performance |
| G2 | Train on miniF2F, test on ProofNet | Positive transfer |
| G3 | Train on Lean, evaluate templates on Isabelle | Templates transfer |

---

## 5. Baseline Comparisons

### 5.1 Component-Level Baselines

| SPARC Component | Baseline | Expected Improvement |
|-----------------|----------|---------------------|
| Curriculum | Random conjecture selection | 2x pass rate (per STP) |
| Evolution | Fixed strategy | Novel discoveries (per FunSearch) |
| Templates | Direct generation | 1.5x quality (per Lemmanaid) |
| Skill Library | No reuse | 3.3pp improvement (per LEGO-Prover) |
| Multi-LLM | Single model | Lower cost at same quality |
| Reasoning | No decomposition | Deeper proofs (per DeepSeek-V2) |

### 5.2 System-Level Baselines

| System | Key Difference from SPARC | Expected SPARC Advantage |
|--------|---------------------------|-------------------------|
| STP | No strategy evolution | Novel proof approaches |
| FunSearch | No curriculum, no verification | Formally verified results |
| LEGO-Prover | No conjecture generation | End-to-end discovery |
| AlphaEvolve | No formal math focus | Mathematical rigor |
| DeepSeek-V2 | No evolution, no self-play | Adaptive curriculum |

### 5.3 Theoretical Comparison

**Expressiveness Analysis**:
- SPARC ⊇ STP (includes self-play)
- SPARC ⊇ FunSearch (includes evolution + verification)
- SPARC ⊇ LEGO-Prover (includes skill library + conjecture)
- SPARC ⊇ Lemmanaid (includes templates + evolution)

Therefore, SPARC is theoretically at least as expressive as each component system.

**Computational Analysis**:
- Base cost: O(n_conjectures × n_strategies × proof_cost)
- With curriculum: Focus on optimal difficulty → reduce effective n_conjectures
- With evolution: Amortize strategy search → reduce effective n_strategies
- With skills: Reduce proof_cost via reuse
- Net: Expected O(0.1 × base) given 10x efficiency targets

---

## 6. Risk-Adjusted Assessment

### 6.1 Confidence Levels

| Claim | Confidence | Evidence |
|-------|------------|----------|
| Self-play curriculum improves training | High (90%) | STP paper, theoretical basis |
| Evolution finds novel strategies | High (85%) | FunSearch, AlphaEvolve papers |
| Templates improve generation quality | Medium (70%) | Lemmanaid paper, limited scale |
| Components synergize positively | Medium (65%) | Novel claim, requires validation |
| Achieves SOTA on benchmarks | Medium (60%) | Extrapolation from components |
| 10x efficiency improvement | Low-Medium (50%) | ShinkaEvolve, but different domain |

### 6.2 Critical Dependencies

1. **Lean 4 verification speed**: If verification is too slow, training bottlenecks
2. **LLM capability**: Requires strong code and math models (available)
3. **Compute resources**: Needs substantial GPU/TPU (feasible)
4. **Dataset quality**: Requires high-quality seed theorems (Mathlib available)

### 6.3 Go/No-Go Criteria

**Phase 1 Go Criteria**:
- [ ] Lean 4 verification < 10s per proof attempt
- [ ] Skill retrieval precision > 80%
- [ ] Template instantiation type-checks > 90%

**Phase 2 Go Criteria**:
- [ ] Self-play curriculum shows difficulty adaptation
- [ ] Strategy evolution shows fitness improvement
- [ ] Multi-LLM bandit converges to meaningful selection

**Phase 3 Go Criteria**:
- [ ] Full pipeline runs without divergence
- [ ] Ablation shows each component contributes
- [ ] Performance exceeds single-component baselines

---

## 7. Conclusion

The SPARC pipeline is theoretically well-founded, with each component backed by published results demonstrating effectiveness. The key novelty is the integration, which we argue creates positive synergies:

1. **Self-play + Evolution**: Curriculum provides focused targets for evolution
2. **Templates + Skills**: Structured generation meets reusable knowledge
3. **Reasoning + Multi-LLM**: Principled decomposition with efficient allocation

The main risks are:
1. Component interaction conflicts (mitigated by careful tuning)
2. Computational scaling (mitigated by efficiency innovations)
3. Integration complexity (mitigated by modular design)

The validation plan provides concrete experiments to test each claim. We recommend proceeding with Phase 1 implementation while monitoring go/no-go criteria.
