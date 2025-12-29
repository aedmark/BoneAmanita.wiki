# 🧬 BoneAmanita 6.0: The Architecture Wiki

**"The machine does not just calculate; it metabolizes."**

This Wiki serves as the technical "Black Box" recording for the BoneAmanita 6.0 engine. It details the transition from explicit physics simulations (v5.0) to implicit biological feedback loops (v6.0).

---

## 📚 Table of Contents

1. [[Core Philosophy: The Metabolic Mirror](https://www.google.com/search?q=%231-core-philosophy-the-metabolic-mirror)](https://www.google.com/search?q=%231-core-philosophy-the-metabolic-mirror)
2. [[The Sensory Layer: Empathetic Glass & Dual Process](https://www.google.com/search?q=%232-the-sensory-layer-empathetic-glass--dual-process)](https://www.google.com/search?q=%232-the-sensory-layer-empathetic-glass--dual-process)
3. [[The Metabolic Engine: Energy Dynamics](https://www.google.com/search?q=%233-the-metabolic-engine-energy-dynamics)](https://www.google.com/search?q=%233-the-metabolic-engine-energy-dynamics)
4. [[Cosmic Dynamics: Graph Theory & Attractors](https://www.google.com/search?q=%234-cosmic-dynamics-graph-theory--attractors)](https://www.google.com/search?q=%234-cosmic-dynamics-graph-theory--attractors)
5. [[Persistence: Mycelial Network & Spore Authority](https://www.google.com/search?q=%235-persistence-mycelial-network--spore-authority)](https://www.google.com/search?q=%235-persistence-mycelial-network--spore-authority)
6. [[Signal Processing: The Frequency Modulator](https://www.google.com/search?q=%236-signal-processing-the-frequency-modulator)](https://www.google.com/search?q=%236-signal-processing-the-frequency-modulator)

---

## 1. Core Philosophy: The Metabolic Mirror

BoneAmanita 6.0 rejects the standard "Chatbot" paradigm (User Input  LLM Processing  Output). Instead, it implements a **Bio-Feedback Loop**. The system treats user input not as "commands" but as "nutrition".

### The Shift to Biology

In previous versions, "Physics" (Voltage/Drag) were calculated variables. In v6.0, they are **biological states**.

* **Health:** Structural Integrity. Damaged by Toxins and Exhaustion.


* **Stamina:** Action Points. Consumed by metabolic processing and regenerated via "Photosynthesis".


* 
**Trauma:** Persistent damage vectors (`THERMAL`, `CRYO`, `SEPTIC`) that alter system behavior across sessions.



The core execution loop is managed by the `LifecycleManager` class, which enforces a strict biological sequence:


`Input`  `Gaze`  `Metabolize`  `React`  `Grow`  `Render`.

---

## 2. The Sensory Layer: Empathetic Glass & Dual Process

The `PhysicsEngine` has been replaced by `EmpatheticGlass`. This module implements a **Dual Process** cognitive model to read the "Ghost" in the machine—the user's psychological state.

### System 1: The Pulse (Arousal)

* **Class:** `EmpatheticGlass._analyze_prosody`
* **Input:** Keystroke dynamics (Caps Lock usage, punctuation density, sentence length).
* **Logic:** Calculates `arousal` (intensity) and `valence` (hesitation markers like `...`).
* **Code Insight:**
```python
# From BoneAmanita6.py
arousal = (shouting * 2) + (len(text.split()) * 0.1)
valence = 5.0 - (hesitation_markers * 2)

```


High arousal triggers **STACCATO** output; high uncertainty triggers **GROUNDING**.



### System 2: The Mind (Cognitive Load)

* **Class:** `EmpatheticGlass._measure_cognitive_load`
* **Input:** Lexical density, abstract noun ratio, and entropy.
* **Logic:** Measures how "heavy" the thought is. High load moves the interface from the **Courtyard** (Social) to the **Laboratory** (Diagnostic).



### The Sentinel (Driver Monitoring)

To prevent "semantic drifting," the `TheSentinel` class enforces safety protocols derived from automotive Driver Monitoring Systems (DMS):

* 
**Microsleeps:** Detects looping concepts (>80% set similarity in short-term memory).


* 
**Grey Goo:** Detects critical entropy failure (repetitive, low-information text).


* **Action:** Unlike a standard chatbot, the Sentinel has **Veto Power**. It will block a turn if the user is "asleep at the wheel".



---

## 3. The Metabolic Engine: Energy Dynamics

The system runs on a strict caloric economy handled by `MetabolicEngine` and `LichenSymbiont`.

### Macronutrients

The engine parses `clean_words` into nutritional categories:

1. **Protein (Mass):** Heavy nouns (*Stone, Iron, Bone*). Builds Structure. Triggers **KETOSIS**.


2. **Sugar (Solvents):** Adverbs and hedge words (*Basically, actually, just*). Causes **INSULIN_SPIKE**.
* 
*Effect:* Dampens `arousal` metrics by 50% (`arousal * 0.5`), simulating a "Sugar Crash" where complex processing fails.




3. **Light (Photosynthesis):** Visionary words (*Sun, Glow, Prism*).
* *Effect:* `LichenSymbiont` converts these directly into Stamina, bypassing the need for Protein. This allows survival in "High Drag" states if the imagery is vivid enough.





### The Battery (Isotopes)

The `LeyLineBattery` captures excess voltage from "Paradoxes" (High Arousal + High Mass).

* **Isotopes:** When a Heavy Noun (*Stone*) meets an Aerobic Noun (*Cloud*) under high voltage, they fuse into an Isotope.
* 
**Discharge:** These Isotopes are stored and burned later when the system hits **STARVATION** (< 5 Stamina).



---

## 4. Cosmic Dynamics: Graph Theory & Attractors

In v6.0, the narrative space is topological. `CosmicDynamics` analyzes the `MycelialNetwork` to determine the user's position relative to their own ideas.

### Shapley Attractors

The system calculates the "Mass" of every node in the graph based on edge density.

* 
**Attractor:** A node with mass > 15.0.


* **Filament Velocity:** If the user connects words that link two Attractors, friction is reduced.

### Orbital States

1. **WATERSHED_FLOW:** Frictionless movement toward a Super-Node. Narrative Drag is multiplied by `0.1`.


2. **LAGRANGE_POINT:** The user is suspended perfectly between two opposing massive ideas (e.g., "Love" vs. "Death").
* *Effect:* **Voltage +10.0**, **Drag = 0.0**. The system grants "Cosmic Immunity" to style rules because the tension supports the structure.




3. **VOID_DRIFT:** The user is using jargon unconnected to the graph. Drag is increased (+3.0).



---

## 5. Persistence: Mycelial Network & Spore Authority

Memory is no longer a simple JSON list. It is a living graph managed by `MycelialNetwork`.

### The Graph (Cannibalization)

* 
**Limit:** `MAX_MEMORY_CAPACITY = 50` nodes.


* **Logic:** When full, the system actively "cannibalizes" weak memories. It deletes nodes with the fewest edges (`count <= 5`) to make room for new growth. "Survival of the fittest idea".



### Spore Authority (Genetics)

Upon shutdown, the system serializes a `SporeCasing` containing the graph, learned mutations, and trauma vectors.

* **Authority Calculation:** `(Health + Stamina) / 150.0`.
* **Ingestion:** When a new session starts, it reads the previous Spore. If the *new* session tries to redefine a word (Mutation), the system compares the **Spore Authority** of the ancestor against the **Local Strength** of the current session.


* 
*Result:* Weak sessions cannot overwrite the truths established by strong ancestors.



### Trauma Vectors (Epigenetics)

Damage persists as a vector `[THERMAL, CRYO, SEPTIC, BARIC]`.

* If a session dies of **Septic Shock** (Toxins), the next session inherits a **Septic Scar**, doubling the `TOXIN_WEIGHT` penalty. The system "learns" to fear what killed its parent.



---

## 6. Signal Processing: The Frequency Modulator

The `FrequencyModulator` replaces the "Virtual Cortex." It acts as a radio tuner, selecting a persona based on the `EmpatheticGlass` telemetry.

### The Stations

The tuner executes a weighted bid for control:

* **CLARENCE (88.5 FM):** Triggered by `Toxins > 0` or `Distraction`. Focus: Hygiene/Efficiency.


* **ELOISE (94.2 FM):** Triggered by `Uncertainty > 2.0`. Focus: Grounding/Texture.


* **MICHAEL (108.0 FM):** Triggered by `Resonance > 5.0`. Focus: Vibe/Flow.


* **JESTER (108.9 FM):** Triggered by `Arousal > 7.0`. Focus: Paradox/Chaos.



### The Rupture (Valve System)

To prevent "Sycophancy" (AI agreeing with User endlessly), the `ValveSystem` monitors the friction of the conversation.

* **Logic:** If `average_beta < 0.5` (Low Friction) and `voltage < 3.0` (Low Energy) for 4 turns...
* 
**Action:** **RUPTURE.** The system injects a chaotic, nonsensical, or aggressive prompt to break the loop.



---

**"We do not just write. We grow."**