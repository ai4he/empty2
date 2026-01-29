# SPARC Implementation Specification

## Technical Implementation Details

---

## 1. System Architecture

### 1.1 Technology Stack

```
+------------------+------------------------------------------+
| Component        | Technology                               |
+------------------+------------------------------------------+
| Proof Assistant  | Lean 4 (with Mathlib)                   |
| Base Models      | DeepSeek-Prover-V2, Gemini Pro/Flash    |
| Orchestration    | Python 3.11+ with asyncio               |
| Vector Database  | ChromaDB or Qdrant                       |
| Embedding Model  | text-embedding-3-large or similar       |
| Compute          | TPU v4 or A100 cluster                  |
| Distributed      | Ray or custom async workers              |
+------------------+------------------------------------------+
```

### 1.2 Directory Structure

```
sparc/
├── core/
│   ├── __init__.py
│   ├── config.py              # Configuration management
│   ├── types.py               # Type definitions
│   └── utils.py               # Utility functions
├── components/
│   ├── conjecturer/
│   │   ├── __init__.py
│   │   ├── generator.py       # Conjecture generation
│   │   ├── curriculum.py      # Curriculum controller
│   │   └── templates.py       # Template management
│   ├── prover/
│   │   ├── __init__.py
│   │   ├── prover.py          # Proof generation
│   │   ├── strategy.py        # Proof strategy representation
│   │   └── evolution.py       # Strategy evolution
│   ├── knowledge/
│   │   ├── __init__.py
│   │   ├── library.py         # Skill library
│   │   ├── retrieval.py       # Retrieval system
│   │   └── clustering.py      # Knowledge clustering
│   ├── reasoning/
│   │   ├── __init__.py
│   │   ├── decomposer.py      # Subgoal decomposition
│   │   └── verifier.py        # Reasoning verification
│   └── orchestration/
│       ├── __init__.py
│       ├── multi_llm.py       # Multi-LLM management
│       ├── bandit.py          # UCB selection
│       └── scheduler.py       # Task scheduling
├── verification/
│   ├── __init__.py
│   ├── lean_interface.py      # Lean 4 interaction
│   ├── feedback.py            # Error parsing
│   └── caching.py             # Result caching
├── training/
│   ├── __init__.py
│   ├── trainer.py             # Main training loop
│   ├── dataset.py             # Dataset management
│   └── metrics.py             # Evaluation metrics
└── experiments/
    ├── configs/               # Experiment configurations
    ├── scripts/               # Run scripts
    └── analysis/              # Analysis notebooks
```

---

## 2. Core Data Types

### 2.1 Conjecture

```python
from dataclasses import dataclass
from typing import List, Optional, Dict, Any
from enum import Enum

class ConjectureStatus(Enum):
    GENERATED = "generated"
    TYPE_CHECKED = "type_checked"
    PROVEN = "proven"
    DISPROVEN = "disproven"
    TIMEOUT = "timeout"

@dataclass
class Conjecture:
    """A mathematical conjecture to be proven or disproven"""
    id: str
    lean_statement: str                    # Formal Lean 4 statement
    natural_language: Optional[str]        # Human-readable description
    template_id: Optional[str]             # Source template if any
    seed_theorem_id: Optional[str]         # Seed theorem if any
    status: ConjectureStatus
    difficulty_estimate: float             # Estimated difficulty [0, 1]
    domain: str                            # Mathematical domain
    metadata: Dict[str, Any]

    # Tracking
    proof_attempts: int = 0
    successful_proofs: int = 0

    @property
    def pass_rate(self) -> float:
        if self.proof_attempts == 0:
            return 0.0
        return self.successful_proofs / self.proof_attempts

    @property
    def is_barely_provable(self) -> bool:
        """Check if conjecture is in optimal difficulty range"""
        return 0.0 < self.pass_rate <= 0.25
```

### 2.2 Proof Strategy

```python
@dataclass
class TacticPreference:
    """Weighted preference for a tactic"""
    tactic_name: str
    weight: float
    conditions: Optional[str] = None  # When to apply

@dataclass
class DecompositionPattern:
    """Pattern for decomposing proof goals"""
    pattern_name: str  # e.g., "induction_on_first_arg"
    template: str      # Template for generating subgoals
    conditions: str    # When this pattern applies

@dataclass
class ProofStrategy:
    """A strategy for attempting proofs"""
    id: str
    name: str
    description: str

    # Core strategy components
    decomposition_patterns: List[DecompositionPattern]
    tactic_preferences: List[TacticPreference]
    skill_retrieval_queries: List[str]
    max_depth: int
    timeout_seconds: float

    # Evolution tracking
    fitness: float = 0.0
    generation: int = 0
    parent_ids: List[str] = None
    mutation_history: List[str] = None

    # Statistics
    attempts: int = 0
    successes: int = 0

    def apply_decomposition(self, goal: str) -> List[str]:
        """Apply decomposition patterns to generate subgoals"""
        subgoals = []
        for pattern in self.decomposition_patterns:
            if self._matches_conditions(goal, pattern.conditions):
                subgoals.extend(self._instantiate_pattern(goal, pattern))
        return subgoals

    def get_tactic_order(self, goal_state: str) -> List[str]:
        """Return prioritized tactics for current goal"""
        applicable = [
            tp for tp in self.tactic_preferences
            if tp.conditions is None or self._matches_conditions(goal_state, tp.conditions)
        ]
        applicable.sort(key=lambda x: x.weight, reverse=True)
        return [tp.tactic_name for tp in applicable]
```

### 2.3 Knowledge Entry

```python
@dataclass
class Skill:
    """A reusable skill (theorem/lemma) in the knowledge library"""
    id: str
    lean_code: str                        # Full Lean 4 code
    statement: str                        # Just the statement
    proof: str                            # Just the proof
    natural_language: Optional[str]
    template_id: Optional[str]

    # Classification
    domain: str
    tactics_used: List[str]
    dependencies: List[str]               # IDs of theorems it uses

    # Metadata
    difficulty: float
    usefulness_score: float = 0.0         # How often it helps other proofs
    retrieval_count: int = 0
    embedding: Optional[List[float]] = None
    cluster_id: Optional[int] = None

    # Provenance
    source: str                           # "mathlib", "generated", "evolved"
    generation_iteration: int = 0

@dataclass
class Template:
    """An abstract theorem template"""
    id: str
    pattern: str                          # e.g., "?op (?op x y) z = ?op x (?op y z)"
    hole_types: Dict[str, str]            # Hole name -> type constraint
    natural_language: Optional[str]

    # Statistics
    instantiation_count: int = 0
    success_count: int = 0

    @property
    def success_rate(self) -> float:
        if self.instantiation_count == 0:
            return 0.0
        return self.success_count / self.instantiation_count
```

---

## 3. Core Components Implementation

### 3.1 Curriculum Controller

```python
class CurriculumController:
    """Manages difficulty progression for conjecture generation"""

    def __init__(
        self,
        target_difficulty_range: Tuple[float, float] = (0.05, 0.25),
        adaptation_rate: float = 0.1,
        history_window: int = 100
    ):
        self.target_min, self.target_max = target_difficulty_range
        self.adaptation_rate = adaptation_rate
        self.history_window = history_window

        self.current_target = (self.target_min + self.target_max) / 2
        self.pass_rate_history: List[float] = []
        self.prover_improvement_history: List[float] = []

    def update(
        self,
        recent_conjectures: List[Conjecture],
        prover_improvement: float
    ) -> float:
        """Update curriculum based on recent results"""

        # Compute current pass rate
        barely_provable = [c for c in recent_conjectures if c.is_barely_provable]
        current_rate = len(barely_provable) / max(len(recent_conjectures), 1)

        self.pass_rate_history.append(current_rate)
        self.prover_improvement_history.append(prover_improvement)

        # Trim history
        if len(self.pass_rate_history) > self.history_window:
            self.pass_rate_history = self.pass_rate_history[-self.history_window:]
            self.prover_improvement_history = self.prover_improvement_history[-self.history_window:]

        # Adapt target
        avg_rate = sum(self.pass_rate_history) / len(self.pass_rate_history)
        avg_improvement = sum(self.prover_improvement_history) / len(self.prover_improvement_history)

        if avg_improvement > 0.1:  # Prover improving fast
            # Make it harder (lower target = harder conjectures)
            self.current_target = max(
                self.target_min,
                self.current_target - self.adaptation_rate
            )
        elif avg_improvement < 0.01:  # Prover struggling
            # Make it easier
            self.current_target = min(
                self.target_max,
                self.current_target + self.adaptation_rate
            )

        return self.current_target

    def get_difficulty_prompt_modifier(self) -> str:
        """Get prompt modifier for conjecture generation"""
        if self.current_target < 0.1:
            return "Generate a challenging conjecture that requires non-trivial proof techniques."
        elif self.current_target > 0.2:
            return "Generate a moderately difficult conjecture that can be proven with standard tactics."
        else:
            return "Generate a conjecture at the boundary of what the prover can handle."
```

### 3.2 Strategy Evolution

```python
class StrategyEvolver:
    """Evolves proof strategies using LLM-based mutation"""

    def __init__(
        self,
        population_size: int = 100,
        num_islands: int = 5,
        migration_interval: int = 20,
        novelty_threshold: float = 0.95,
        llm_orchestrator: 'MultiLLMOrchestrator' = None
    ):
        self.population_size = population_size
        self.num_islands = num_islands
        self.migration_interval = migration_interval
        self.novelty_threshold = novelty_threshold
        self.llm = llm_orchestrator

        self.islands: List[List[ProofStrategy]] = [[] for _ in range(num_islands)]
        self.generation = 0
        self.embedding_cache: Dict[str, List[float]] = {}

    def initialize(self, seed_strategies: List[ProofStrategy]):
        """Initialize islands with seed strategies"""
        for i, strategy in enumerate(seed_strategies):
            island_idx = i % self.num_islands
            self.islands[island_idx].append(strategy)

    def evolve_generation(self, fitness_feedback: Dict[str, float]) -> List[ProofStrategy]:
        """Run one generation of evolution"""

        # Update fitness scores
        for island in self.islands:
            for strategy in island:
                if strategy.id in fitness_feedback:
                    strategy.fitness = fitness_feedback[strategy.id]

        new_strategies = []

        for island_idx, island in enumerate(self.islands):
            # Sort by fitness
            island.sort(key=lambda s: s.fitness, reverse=True)

            # Select parents (fitness-weighted)
            parents = self._sample_parents(island, k=2)

            # Generate mutations
            for _ in range(self.population_size // self.num_islands // 2):
                # Choose mutation type
                mutation_type = random.choice(['tactic_reorder', 'decomposition_modify', 'crossover'])

                if mutation_type == 'crossover' and len(parents) >= 2:
                    child = self._crossover(parents[0], parents[1])
                else:
                    child = self._mutate(parents[0], mutation_type)

                # Novelty check
                if self._is_novel(child, island):
                    child.generation = self.generation
                    new_strategies.append(child)
                    island.append(child)

            # Prune to maintain population size
            island.sort(key=lambda s: s.fitness, reverse=True)
            self.islands[island_idx] = island[:self.population_size // self.num_islands]

        # Migration
        if self.generation % self.migration_interval == 0:
            self._migrate()

        self.generation += 1
        return new_strategies

    def _mutate(self, parent: ProofStrategy, mutation_type: str) -> ProofStrategy:
        """Apply LLM-based mutation"""
        prompt = self._build_mutation_prompt(parent, mutation_type)

        model = self.llm.select_model('strategy_mutation')
        response = model.generate(prompt)

        child = self._parse_strategy_response(response)
        child.parent_ids = [parent.id]
        child.mutation_history = parent.mutation_history + [mutation_type]

        return child

    def _crossover(self, parent1: ProofStrategy, parent2: ProofStrategy) -> ProofStrategy:
        """Combine elements from two parent strategies"""
        prompt = f"""
        Combine the following two proof strategies into a new strategy that
        takes the best elements from each:

        Strategy 1: {parent1.description}
        Decomposition patterns: {parent1.decomposition_patterns}
        Tactics: {parent1.tactic_preferences}

        Strategy 2: {parent2.description}
        Decomposition patterns: {parent2.decomposition_patterns}
        Tactics: {parent2.tactic_preferences}

        Create a new strategy that synergizes their approaches.
        """

        model = self.llm.select_model('strategy_mutation')
        response = model.generate(prompt)

        child = self._parse_strategy_response(response)
        child.parent_ids = [parent1.id, parent2.id]
        child.mutation_history = ['crossover']

        return child

    def _is_novel(self, strategy: ProofStrategy, island: List[ProofStrategy]) -> bool:
        """Check if strategy is sufficiently different from population"""
        strategy_embedding = self._get_embedding(strategy)

        for existing in island:
            existing_embedding = self._get_embedding(existing)
            similarity = self._cosine_similarity(strategy_embedding, existing_embedding)
            if similarity > self.novelty_threshold:
                return False

        return True
```

### 3.3 Knowledge Library

```python
class KnowledgeLibrary:
    """Manages growing library of skills, templates, and strategies"""

    def __init__(
        self,
        max_skills: int = 50000,
        max_templates: int = 1000,
        embedding_model: str = 'text-embedding-3-large',
        vector_db_path: str = './knowledge_db'
    ):
        self.max_skills = max_skills
        self.max_templates = max_templates
        self.embedding_model = embedding_model

        # Vector stores
        self.skill_store = ChromaDB(path=f"{vector_db_path}/skills")
        self.template_store = ChromaDB(path=f"{vector_db_path}/templates")

        # In-memory indices for fast access
        self.skills: Dict[str, Skill] = {}
        self.templates: Dict[str, Template] = {}
        self.clusters: Dict[int, List[str]] = {}  # cluster_id -> skill_ids

    def add_skill(self, skill: Skill) -> bool:
        """Add a new skill to the library"""

        # Check for duplicates
        if self._is_duplicate(skill):
            return False

        # Compute embedding
        skill.embedding = self._compute_embedding(skill.lean_code)

        # Assign to cluster
        skill.cluster_id = self._assign_cluster(skill)

        # Add to stores
        self.skills[skill.id] = skill
        self.skill_store.add(
            id=skill.id,
            embedding=skill.embedding,
            metadata={
                'domain': skill.domain,
                'difficulty': skill.difficulty,
                'tactics': skill.tactics_used
            }
        )

        # Update cluster
        if skill.cluster_id not in self.clusters:
            self.clusters[skill.cluster_id] = []
        self.clusters[skill.cluster_id].append(skill.id)

        # Prune if needed
        if len(self.skills) > self.max_skills:
            self._prune_skills()

        return True

    def retrieve_skills(
        self,
        query: str,
        conjecture: Conjecture,
        strategy: ProofStrategy,
        k: int = 10
    ) -> List[Skill]:
        """Retrieve relevant skills for a proof attempt"""

        # Build composite query
        query_parts = [
            query,
            conjecture.lean_statement,
            strategy.skill_retrieval_queries[0] if strategy.skill_retrieval_queries else ""
        ]
        query_text = " ".join(query_parts)

        # Get embedding
        query_embedding = self._compute_embedding(query_text)

        # Search
        results = self.skill_store.query(
            embedding=query_embedding,
            n_results=k * 2,  # Over-retrieve for filtering
            filter={
                'domain': {'$in': [conjecture.domain, 'general']}
            }
        )

        # Filter and rank
        skills = [self.skills[r['id']] for r in results if r['id'] in self.skills]

        # Boost by usefulness
        skills.sort(key=lambda s: s.usefulness_score * 0.3 + results[skills.index(s)]['score'] * 0.7, reverse=True)

        # Update retrieval count
        for skill in skills[:k]:
            skill.retrieval_count += 1

        return skills[:k]

    def extract_template(self, theorem: str) -> Optional[Template]:
        """Extract an abstract template from a proven theorem"""
        # Replace specific functions with holes
        # Replace specific types with type holes
        # Preserve logical structure

        template_pattern = self._abstract_to_template(theorem)

        if template_pattern is None:
            return None

        template = Template(
            id=f"template_{hash(template_pattern)}",
            pattern=template_pattern,
            hole_types=self._infer_hole_types(template_pattern),
            natural_language=self._generate_template_description(template_pattern)
        )

        return template

    def _prune_skills(self):
        """Remove least useful skills"""
        # Sort by usefulness and recency
        scored_skills = [
            (skill_id, skill.usefulness_score + 0.1 * skill.retrieval_count)
            for skill_id, skill in self.skills.items()
        ]
        scored_skills.sort(key=lambda x: x[1])

        # Remove bottom 10%
        to_remove = scored_skills[:len(scored_skills) // 10]
        for skill_id, _ in to_remove:
            del self.skills[skill_id]
            self.skill_store.delete(skill_id)
```

### 3.4 Multi-LLM Orchestrator

```python
class MultiLLMOrchestrator:
    """Manages multiple LLMs with bandit-based selection"""

    def __init__(
        self,
        models: Dict[str, 'LLMClient'],
        exploration_coefficient: float = 2.0
    ):
        self.models = models
        self.exploration_coefficient = exploration_coefficient

        # Per-task bandits
        self.task_types = ['conjecture', 'decomposition', 'proof', 'strategy_mutation']
        self.bandits: Dict[str, Dict[str, BanditArm]] = {
            task: {
                model_name: BanditArm()
                for model_name in models.keys()
            }
            for task in self.task_types
        }

    def select_model(self, task_type: str) -> 'LLMClient':
        """Select best model for task using UCB1"""

        bandit = self.bandits[task_type]
        total_pulls = sum(arm.pulls for arm in bandit.values())

        if total_pulls == 0:
            # Random selection initially
            model_name = random.choice(list(self.models.keys()))
        else:
            # UCB1 selection
            ucb_scores = {}
            for model_name, arm in bandit.items():
                if arm.pulls == 0:
                    ucb_scores[model_name] = float('inf')
                else:
                    exploitation = arm.total_reward / arm.pulls
                    exploration = self.exploration_coefficient * math.sqrt(
                        math.log(total_pulls) / arm.pulls
                    )
                    ucb_scores[model_name] = exploitation + exploration

            model_name = max(ucb_scores, key=ucb_scores.get)

        # Track selection
        self.bandits[task_type][model_name].pulls += 1

        return self.models[model_name]

    def update_reward(self, task_type: str, model_name: str, reward: float):
        """Update bandit with observed reward"""
        # Use relative improvement as reward (per ShinkaEvolve)
        self.bandits[task_type][model_name].total_reward += max(reward, 0)

@dataclass
class BanditArm:
    pulls: int = 0
    total_reward: float = 0.0
```

---

## 4. Main Training Loop

```python
class SPARCTrainer:
    """Main SPARC training loop"""

    def __init__(self, config: SPARCConfig):
        self.config = config

        # Initialize components
        self.conjecturer = ConjecturerModule(config.conjecturer_config)
        self.prover = ProverModule(config.prover_config)
        self.knowledge = KnowledgeLibrary(config.knowledge_config)
        self.curriculum = CurriculumController(config.curriculum_config)
        self.evolver = StrategyEvolver(config.evolution_config)
        self.orchestrator = MultiLLMOrchestrator(config.llm_config)
        self.verifier = Lean4Verifier(config.lean_config)
        self.reasoning = ReasoningEngine(config.reasoning_config)

        # Metrics
        self.metrics = MetricsTracker()

    async def train(self, num_iterations: int):
        """Main training loop"""

        for iteration in range(num_iterations):
            logger.info(f"Starting iteration {iteration}")

            # Phase 1: Generate conjectures
            conjectures = await self._generate_conjectures()
            self.metrics.log('conjectures_generated', len(conjectures))

            # Phase 2: Attempt proofs with strategy population
            results = await self._attempt_proofs(conjectures)
            self.metrics.log('proofs_attempted', len(results))

            # Phase 3: Update curriculum
            self._update_curriculum(conjectures, results)

            # Phase 4: Evolve strategies
            await self._evolve_strategies(results)

            # Phase 5: Update knowledge library
            self._update_knowledge(results)

            # Phase 6: Update models (if using fine-tuning)
            if iteration % self.config.model_update_interval == 0:
                await self._update_models(results)

            # Log metrics
            self._log_iteration_metrics(iteration)

    async def _generate_conjectures(self) -> List[Conjecture]:
        """Generate conjectures using templates and curriculum"""

        conjectures = []

        # Get curriculum guidance
        difficulty_modifier = self.curriculum.get_difficulty_prompt_modifier()

        # Sample seeds from library
        seeds = self.knowledge.sample_seeds(k=self.config.seeds_per_iteration)

        for seed in seeds:
            # Retrieve relevant templates
            templates = self.knowledge.retrieve_templates(seed, k=5)

            # Generate with reasoning
            reasoning = await self.reasoning.decompose_seed(seed)

            # Generate conjectures
            model = self.orchestrator.select_model('conjecture')
            prompt = self._build_conjecture_prompt(
                seed, templates, reasoning, difficulty_modifier
            )

            response = await model.generate(prompt)
            new_conjectures = self._parse_conjectures(response)

            # Type-check
            for conj in new_conjectures:
                if await self.verifier.type_check(conj.lean_statement):
                    conj.status = ConjectureStatus.TYPE_CHECKED
                    conjectures.append(conj)

        return conjectures

    async def _attempt_proofs(
        self,
        conjectures: List[Conjecture]
    ) -> List[ProofResult]:
        """Attempt proofs using strategy population"""

        results = []
        strategies = self.evolver.get_top_strategies(k=self.config.strategies_per_conjecture)

        for conj in conjectures:
            for strategy in strategies:
                # Retrieve skills
                skills = self.knowledge.retrieve_skills(
                    query=conj.natural_language or "",
                    conjecture=conj,
                    strategy=strategy,
                    k=10
                )

                # Decompose with reasoning
                decomposition = await self.reasoning.decompose(
                    conj, strategy, skills
                )

                # Attempt proof
                model = self.orchestrator.select_model('proof')
                proof_attempt = await self.prover.attempt(
                    conjecture=conj,
                    strategy=strategy,
                    decomposition=decomposition,
                    skills=skills,
                    model=model
                )

                # Verify
                verification = await self.verifier.verify(proof_attempt)

                # Record result
                result = ProofResult(
                    conjecture=conj,
                    strategy=strategy,
                    proof=proof_attempt,
                    verification=verification,
                    skills_used=skills
                )
                results.append(result)

                # Update statistics
                conj.proof_attempts += 1
                if verification.success:
                    conj.successful_proofs += 1
                    conj.status = ConjectureStatus.PROVEN
                    break  # Move to next conjecture

        return results
```

---

## 5. Configuration

```python
@dataclass
class SPARCConfig:
    """Complete SPARC configuration"""

    # General
    num_iterations: int = 1000
    seeds_per_iteration: int = 100
    strategies_per_conjecture: int = 5
    model_update_interval: int = 10

    # Curriculum
    curriculum_config: CurriculumConfig = field(default_factory=lambda: CurriculumConfig(
        target_difficulty_range=(0.05, 0.25),
        adaptation_rate=0.1,
        history_window=100
    ))

    # Evolution
    evolution_config: EvolutionConfig = field(default_factory=lambda: EvolutionConfig(
        population_size=100,
        num_islands=5,
        migration_interval=20,
        novelty_threshold=0.95,
        mutation_rate=0.3
    ))

    # Knowledge
    knowledge_config: KnowledgeConfig = field(default_factory=lambda: KnowledgeConfig(
        max_skills=50000,
        max_templates=1000,
        embedding_model='text-embedding-3-large',
        clustering_threshold=0.8
    ))

    # LLMs
    llm_config: LLMConfig = field(default_factory=lambda: LLMConfig(
        models={
            'deepseek_prover': DeepSeekProverV2Config(),
            'gemini_flash': GeminiFlashConfig(),
            'gemini_pro': GeminiProConfig(),
            'claude_opus': ClaudeOpusConfig()
        },
        exploration_coefficient=2.0
    ))

    # Verification
    lean_config: LeanConfig = field(default_factory=lambda: LeanConfig(
        timeout_seconds=60,
        max_parallel=32,
        mathlib_version='v4.8.0'
    ))
```

---

## 6. Expected Resource Requirements

### Compute

| Component | Resource | Estimate |
|-----------|----------|----------|
| LLM Inference | TPU v4-32 or 4x A100 | $50-100/hour |
| Lean Verification | 64 CPU cores | $5-10/hour |
| Vector DB | 32GB RAM | Included |
| Training (if fine-tuning) | TPU v4-128 | $500-1000/run |

### Timeline

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| Phase 1: Infrastructure | 2 months | Working Lean interface, knowledge library |
| Phase 2: Components | 2 months | All components integrated |
| Phase 3: Training | 2 months | Initial results on benchmarks |
| Phase 4: Optimization | 2 months | SOTA performance |

### Data

| Dataset | Size | Purpose |
|---------|------|---------|
| Mathlib | 1M+ lines | Seed skills, training |
| LeanWorkbook | 57K problems | Evaluation |
| miniF2F | 488 problems | Evaluation |
| ProofNet | 300+ problems | Evaluation |

---

## 7. Success Criteria

### Quantitative

- [ ] miniF2F-test: >90% (current SOTA: 88.9%)
- [ ] LeanWorkbook: >32% (current SOTA: 28.5%)
- [ ] ProofNet: >40% (current SOTA: 37.1%)
- [ ] Sample efficiency: <100K evaluations to SOTA (vs millions for FunSearch)
- [ ] Novel theorems: >100 verified, non-trivial theorems

### Qualitative

- [ ] At least one theorem deemed "interesting" by mathematician review
- [ ] Strategies show clear specialization per domain
- [ ] Templates demonstrate cross-domain transfer
- [ ] System runs stably for 1000+ iterations
