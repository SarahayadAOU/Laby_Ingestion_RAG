# Enriched RAG Ingestion Chunks – Laby 5-12 Psychomotor Assessment
## Structured Knowledge Base for Psychomotor Therapist RAG System

> **Format convention:**
> Each chunk follows the template from the paper:
> `chunk_id | source | element_type | semantic_tags | content | linked_chunks`
>
> Three source types: **BPMN** (process tasks/gateways), **ONTOLOGY** (OWL classes/properties/instances), **MANUAL** (Laby 5-12 manual sections).
> Triangulated triplets are marked with 🔺.

---

## ═══════════════════════════════════════════════════════════
## PART A – BPMN CHUNKS
## ═══════════════════════════════════════════════════════════

---

### CHUNK BPMN-TASK-01
```
chunk_id:      BPMN-Task-01
source:        BPMN
element_type:  task
semantic_tags: [laby:Child, laby:TestSession, laby:AgeGroup, laby:Sex]
linked_chunks: [ONT-Class-01, ONT-Class-02, MAN-Sec-01]
```
**Task:** T1 – Collect Child Information

**Description:** The psychomotor therapist collects the child's demographic and clinical information before administering the test.

**Inputs:**
- Referral form
- Child's date of birth (→ age in months)
- Biological sex (Female / Male)
- Reason for referral (ADHD suspicion, motor difficulties, learning issues)
- Previous assessments (if any)

**Outputs:**
- Child profile: age in months, sex, AgeGroup (5-7 years OR 8-12 years)
- Test session initialised

**Key clinical decision triggered:** Age group assignment determines which test version and which normative tables will be used.

**Predecessor:** Start Event
**Successor:** GW1 – Select Test Version

---

### CHUNK BPMN-TASK-02a
```
chunk_id:      BPMN-Task-02a
source:        BPMN
element_type:  task
semantic_tags: [laby:ScreeningVersion, laby:Maze, laby:AngularMaze, laby:CircularMaze]
linked_chunks: [ONT-Class-04, ONT-Class-05, MAN-Sec-02]
```
**Task:** T2a – Prepare Screening Version (6 mazes)

**Description:** The screening version is used for first-line examination. It contains 6 mazes selected by age group.

**Age 5-7 years:** Angular mazes 1-6
**Age 8-12 years:** Circular mazes 7-12

**Materials required:** Red fine-tip marker, notation sheet, stopwatch.

**Predecessor:** GW1 (condition: first-line / systematic screening)
**Successor:** T3 – Administer Example Maze

---

### CHUNK BPMN-TASK-02b
```
chunk_id:      BPMN-Task-02b
source:        BPMN
element_type:  task
semantic_tags: [laby:StandardVersion, laby:Maze, laby:AngularMaze, laby:CircularMaze, laby:AeratedMaze, laby:CompactMaze]
linked_chunks: [ONT-Class-04, ONT-Class-05, MAN-Sec-02]
```
**Task:** T2b – Prepare Standard Version (9 mazes)

**Description:** The standard version is used for specialised ADHD consultation, longitudinal follow-up, or treatment monitoring.

**Age 5-7 years:** Mazes 1-9 (angular + circular aerated)
**Age 8-12 years:** Mazes 4-12 (angular compact + circular)

**Note:** Both versions share 6 common mazes, enabling longitudinal comparison.

**Predecessor:** GW1 (condition: specialised consultation / longitudinal)
**Successor:** T3 – Administer Example Maze

---

### CHUNK BPMN-TASK-03
```
chunk_id:      BPMN-Task-03
source:        BPMN
element_type:  task
semantic_tags: [laby:TestSession, laby:Maze, laby:Child]
linked_chunks: [ONT-Class-02, MAN-Sec-03]
```
**Task:** T3 – Administer Example Maze and Standardised Instructions

**Description:** Before the scored mazes, the therapist presents an example maze with the following standardised verbal instructions (verbatim from manual):

> *"Tu vas jouer au jeu des labyrinthes ; il faut tracer le chemin qui rejoint le départ à l'arrivée (montrer chaque emplacement et demander à l'enfant de tracer avec son doigt avant d'utiliser le stylo) ; si tu te trompes tu peux revenir en arrière pour trouver le bon chemin ; tu ne dois pas traverser les lignes, c'est comme un mur, tu ne dois pas couper les coins ; essaie de ne pas t'arrêter pendant que tu traces le chemin."*

Timing instruction: *"Maintenant, tu vas être chronométré mais prends le temps de bien regarder et de tracer pour ne pas te tromper."*

**Permitted interventions during scored mazes:**
- Child crosses lines ignoring constraints → repeat instruction
- Child traces from the exit → redirect
- Child traces outside work zone → redirect

**Note:** Child may rotate the sheet at any time. Example maze does NOT count toward scoring.

**Predecessor:** T2a or T2b
**Successor:** T4 – Administer Next Maze (loop)

---

### CHUNK BPMN-TASK-05
```
chunk_id:      BPMN-Task-05
source:        BPMN
element_type:  task
semantic_tags: [laby:LC_Measure, laby:lcValue, laby:DelayAversionIndex, laby:ImpulsivityProfile]
linked_chunks: [ONT-Class-06, ONT-Prop-01, MAN-Sec-05]
```
**Task:** T5 – Record LC – Lignes Coupées (Line Crossings)

**Definition:** Count each instance where the child's red trace **clearly crosses** a printed maze wall, with ink visible on **both sides** of the wall.

**Counting rules:**
| Count | Do NOT count |
|---|---|
| Clear crossing, gap between wall and trace | Touch or graze (ink on one side only) |
| Ink visible on both sides of wall | Sub-pixel proximity |
| — | Hesitation marks, wobble within correct corridor |
| — | Minor double-tracing within the path |

**Clinical significance:**
- **Primary indicator of delay aversion** (Sonuga-Barke, 2003): child rushes through maze, sacrificing precision to reduce task duration
- **Motor impulsivity**: inability to maintain motor control simultaneously with visual problem-solving
- **Cognitive-motor impulsivity** (Glicksohn et al., 2006): LC loads on impulsivity factor

**Formula contribution:**
- `DelayAversionIndex = (LC / TT) × 60`
- `GeneralErrorIndex = [(LC + MD + DP/10) / TT] × 60`

**Predecessor:** T4 (maze administered)
**Successor:** T6 – Record MD

---

### CHUNK BPMN-TASK-06
```
chunk_id:      BPMN-Task-06
source:        BPMN
element_type:  task
semantic_tags: [laby:MD_Measure, laby:mdValue, laby:PlanningDeficitProfile, laby:GeneralErrorIndex]
linked_chunks: [ONT-Class-07, ONT-Prop-02, MAN-Sec-06]
```
**Task:** T6 – Record MD – Mauvaises Directions (Wrong Directions / Dead-end Entries)

**Definition:** Count each instance where the child enters a dead-end corridor. A dead-end entry is recorded when the trace **exceeds the corridor limit by more than one pen-stroke width**.

**Counting rules:**
| Count | Do NOT count |
|---|---|
| Trace enters dead-end beyond one stroke width | Slight hesitation at junction without entering |
| Each dead-end entry = 1 MD | Reversals within the correct path |

**Clinical significance:**
- **Primary indicator of planning deficit**: child does not scan ahead before committing the pencil to a direction
- **Low prospective memory**: failure to maintain path alternatives in working memory
- **Executive function deficit** (Barkley, 1997): impaired planning component of frontal functions
- More frequent in **branching mazes** (ramifications) where prospective planning is essential

**Formula contribution:**
- `GeneralErrorIndex = [(LC + MD + DP/10) / TT] × 60`

**Predecessor:** T5 – Record LC
**Successor:** T7 – Record DP

---

### CHUNK BPMN-TASK-07
```
chunk_id:      BPMN-Task-07
source:        BPMN
element_type:  task
semantic_tags: [laby:DP_Measure, laby:dpValue, laby:InhibitionDeficitProfile, laby:InhibitionIndex]
linked_chunks: [ONT-Class-08, ONT-Prop-03, MAN-Sec-07]
```
**Task:** T7 – Record DP – Distance Parcourue en Plus (Extra Distance Travelled)

**Definition:** Count the number of **grid squares** traced inside dead-end corridors, using the superimposed correction transparency grid. Round-trips are counted **only once**.

**Measurement tool:** Superimposable quadrillé or segmenté transparency grid.

**Clinical significance:**
- **Indicator of poor self-monitoring**: child does not detect the error and correct course
- **Inability to inhibit erroneous motor trace**: child persists far into dead ends
- Children with ADHD (inhibition pathway) show significantly larger DP values
- Maps to **Barkley's behavioural inhibition model**: failure of inhibitory control over motor output

**Formula contribution:**
- `InhibitionIndex = ((DP/10) / TT) × 60`
- `GeneralErrorIndex = [(LC + MD + DP/10) / TT] × 60`
- DP is divided by 10 to give it similar weight to LC and MD in the general index

**Predecessor:** T6 – Record MD
**Successor:** T8 – Record TT

---

### CHUNK BPMN-TASK-08
```
chunk_id:      BPMN-Task-08
source:        BPMN
element_type:  task
semantic_tags: [laby:TT_Measure, laby:ttValue, laby:CompositeIndex]
linked_chunks: [ONT-Class-09, ONT-Prop-04, MAN-Sec-08]
```
**Task:** T8 – Record TT – Temps Total (Total Time in Seconds)

**Definition:** Stop the stopwatch when the child completes the maze. Record total time in seconds, including both **observation time** (scanning the maze) and **tracing time**.

**Clinical significance:**
- TT is the **denominator in all three composite indices**, normalising error counts per minute to enable inter-subject comparison
- **Very fast TT + high LC** → strong delay aversion signal (child rushes)
- **Very slow TT + high MD/DP** → planning/inhibition deficit signal (child struggles to find path)
- **Very slow TT + low errors** → careful, methodical approach (normal or over-controlled profile)

**Predecessor:** T7 – Record DP
**Successor:** GW2 – More Mazes?

---

### CHUNK BPMN-TASK-09
```
chunk_id:      BPMN-Task-09
source:        BPMN
element_type:  task
semantic_tags: [laby:GeneralErrorIndex, laby:DelayAversionIndex, laby:InhibitionIndex, laby:CompositeIndex]
linked_chunks: [ONT-Class-10, ONT-Class-11, ONT-Class-12, MAN-Sec-09]
```
**Task:** T9 – Compute Composite Indices

**Formulae:**

| Index | Formula | Clinical Meaning |
|---|---|---|
| **General Error Index (GI)** | `[(ΣLC + ΣMD + ΣDP/10) / ΣTT] × 60` | Global error rate per minute |
| **Delay Aversion Index (DA)** | `(ΣLC / ΣTT) × 60` | Line-crossing rate per minute |
| **Inhibition Index (Inhib)** | `((ΣDP/10) / ΣTT) × 60` | Persistence-in-error rate per minute |

**Notes:**
- All sums (Σ) are across all mazes in the session
- Multiplying by 60 converts the rate to per-minute units
- DP is divided by 10 to equalise its weight with LC and MD

**Predecessor:** GW2 (all mazes complete)
**Successor:** T10 – Compare to Norms

---

### CHUNK BPMN-TASK-10
```
chunk_id:      BPMN-Task-10
source:        BPMN
element_type:  task
semantic_tags: [laby:NormativeThreshold, laby:AgeGroup, laby:Sex, laby:isAboveNorm]
linked_chunks: [ONT-Inst-01, ONT-Inst-02, ONT-Inst-03, MAN-Sec-10]
```
**Task:** T10 – Compare Indices to Age- and Sex-Stratified Norms

**Normative Reference Table (Standard Version):**

| Index | Group | Mean | SD | Threshold (M+1SD) |
|---|---|---|---|---|
| General Error Index | Girls 5-7 yrs | 4.5 | 2.7 | **7.2** |
| General Error Index | Boys 5-7 yrs | 5.8 | 3.3 | **9.1** |
| General Error Index | Girls 8-11 yrs | 4.3 | 3.1 | **7.4** |
| General Error Index | Boys 8-11 yrs | 5.5 | 3.4 | **8.9** |
| General Error Index | Girls 12 yrs | 2.9 | 2.2 | **5.1** |
| General Error Index | Boys 12 yrs | 3.6 | 2.2 | **5.8** |
| Delay Aversion Index | Girls 8-11 yrs | 1.2 | 1.3 | **2.5** |
| Delay Aversion Index | Boys 8-11 yrs | 2.0 | 1.8 | **3.8** |
| Inhibition Index | Girls 8-11 yrs | 1.3 | 1.0 | **2.3** |
| Inhibition Index | Boys 8-11 yrs | 1.5 | 1.0 | **2.5** |

**Decision rule:** `isAboveNorm = TRUE` if child's index > Mean + 1 SD

**Predecessor:** T9 – Compute Indices
**Successor:** GW3 – General Index Above Norm?

---

### CHUNK BPMN-GW-03
```
chunk_id:      BPMN-GW-03
source:        BPMN
element_type:  gateway
semantic_tags: [laby:GeneralErrorIndex, laby:isAboveNorm, laby:PlanningDeficitProfile]
linked_chunks: [ONT-Class-10, ONT-Class-14, MAN-Sec-09]
```
**Gateway:** GW3 – General Error Index Above Norm?

**Type:** XOR (Exclusive)
**Incoming:** T10 – Compare to Norms
**Outgoing:**
- `GI_above_norm = TRUE` → T11a: Flag Planning Deficit
- `GI_above_norm = FALSE` → GW4: Delay Aversion Above Norm?

**Clinical reasoning:**
High GI indicates the child commits many errors relative to time. The MD component of GI is the main driver of planning deficit classification. If GI is elevated but DA and Inhib are not, the issue is primarily planning-related (Barkley model).

---

### CHUNK BPMN-GW-04
```
chunk_id:      BPMN-GW-04
source:        BPMN
element_type:  gateway
semantic_tags: [laby:DelayAversionIndex, laby:isAboveNorm, laby:ImpulsivityProfile]
linked_chunks: [ONT-Class-11, ONT-Class-13, MAN-Sec-05]
```
**Gateway:** GW4 – Delay Aversion Index Above Norm?

**Type:** XOR (Exclusive)
**Incoming:** GW3 (GI normal) OR T11a (planning flagged)
**Outgoing:**
- `DA_above_norm = TRUE` → T11b: Flag Impulsivity / Delay Aversion
- `DA_above_norm = FALSE` → GW5: Inhibition Above Norm?

**Clinical reasoning:**
Elevated DA (high LC rate) indicates the child rushes, cutting lines to reduce task duration. This is the hallmark of the delay-aversion pathway (Sonuga-Barke, 2003). Girls have systematically lower DA than boys at all ages (significant sex effect, p<0.0001).

---

### CHUNK BPMN-GW-05
```
chunk_id:      BPMN-GW-05
source:        BPMN
element_type:  gateway
semantic_tags: [laby:InhibitionIndex, laby:isAboveNorm, laby:InhibitionDeficitProfile]
linked_chunks: [ONT-Class-12, ONT-Class-15, MAN-Sec-07]
```
**Gateway:** GW5 – Inhibition Index Above Norm?

**Type:** XOR (Exclusive)
**Incoming:** GW4 (DA normal) OR T11b (impulsivity flagged)
**Outgoing:**
- `Inhib_above_norm = TRUE` → T11c: Flag Inhibition Deficit
- `Inhib_above_norm = FALSE` → GW6: Multiple Profiles?

**Clinical reasoning:**
Elevated Inhibition Index (high DP rate) indicates the child persists far into dead ends without self-correcting. This maps to Barkley's behavioural inhibition deficit. Children aged 8-11 have significantly higher inhibition indices than 12-year-olds (developmental improvement).

---

## ═══════════════════════════════════════════════════════════
## PART B – ONTOLOGY CHUNKS
## ═══════════════════════════════════════════════════════════

---

### CHUNK ONT-Class-01
```
chunk_id:      ONT-Class-01
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:Child, laby:ageInMonths, laby:hasSex, laby:belongsToAgeGroup]
linked_chunks: [BPMN-Task-01, MAN-Sec-01]
```
**Class:** `laby:Child`
**Superclass:** owl:Thing
**Subclasses:** (none – leaf class)

**Description:** A child between 5 years 0 months and 12 years 11 months who performs the Laby 5-12 test.

**Data Properties:**
| Property | Type | Description |
|---|---|---|
| `laby:ageInMonths` | xsd:integer | Chronological age in months at time of testing |

**Object Properties:**
| Property | Range | Description |
|---|---|---|
| `laby:hasSex` | laby:Sex | Biological sex (Female/Male) – required for normative comparison |
| `laby:belongsToAgeGroup` | laby:AgeGroup | YoungAgeGroup (5-7) or OlderAgeGroup (8-12) |
| `laby:hasSession` | laby:TestSession | Links child to their test session(s) |

---

### CHUNK ONT-Class-06
```
chunk_id:      ONT-Class-06
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:LC_Measure, laby:lcValue, laby:DelayAversionIndex, laby:ImpulsivityProfile]
linked_chunks: [BPMN-Task-05, BPMN-GW-04, MAN-Sec-05]
```
**Class:** `laby:LC_Measure`
**Superclass:** `laby:ErrorMeasure`
**Subclasses:** (none)

**Description:** Lignes Coupées (LC) – Line Crossings. Count of times the child's red trace clearly crosses a printed maze wall (ink visible on both sides).

**Data Properties:**
| Property | Type | Description |
|---|---|---|
| `laby:lcValue` | xsd:integer | Raw count of line crossings for one maze |

**Theoretical grounding:**
- Delay aversion (Sonuga-Barke, 2003): child rushes, sacrifices precision
- Cognitive-motor impulsivity (Glicksohn et al., 2006)
- Correlates with impulsivity measures (Barratt, 1993)

**Formula role:** Numerator in DelayAversionIndex; component of GeneralErrorIndex

---

### CHUNK ONT-Class-07
```
chunk_id:      ONT-Class-07
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:MD_Measure, laby:mdValue, laby:PlanningDeficitProfile, laby:GeneralErrorIndex]
linked_chunks: [BPMN-Task-06, BPMN-GW-03, MAN-Sec-06]
```
**Class:** `laby:MD_Measure`
**Superclass:** `laby:ErrorMeasure`
**Subclasses:** (none)

**Description:** Mauvaises Directions (MD) – Wrong Directions. Count of dead-end entries (trace exceeds corridor limit by more than one pen-stroke width).

**Data Properties:**
| Property | Type | Description |
|---|---|---|
| `laby:mdValue` | xsd:integer | Raw count of wrong directions for one maze |

**Theoretical grounding:**
- Executive function deficit (Barkley, 1997): poor planning
- Low prospective memory: failure to maintain path alternatives
- Frontal lobe involvement: prefrontal dorsolateral cortex (Kirsch et al., 2006)

**Formula role:** Component of GeneralErrorIndex

---

### CHUNK ONT-Class-08
```
chunk_id:      ONT-Class-08
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:DP_Measure, laby:dpValue, laby:InhibitionDeficitProfile, laby:InhibitionIndex]
linked_chunks: [BPMN-Task-07, BPMN-GW-05, MAN-Sec-07]
```
**Class:** `laby:DP_Measure`
**Superclass:** `laby:ErrorMeasure`
**Subclasses:** (none)

**Description:** Distance Parcourue en Plus (DP) – Extra Distance Travelled. Grid squares traced inside dead-end corridors (round-trips counted once).

**Data Properties:**
| Property | Type | Description |
|---|---|---|
| `laby:dpValue` | xsd:decimal | Extra distance in grid squares for one maze |

**Theoretical grounding:**
- Behavioural inhibition deficit (Barkley, 1997): cannot inhibit erroneous motor trace
- Poor self-monitoring: low auto-observation capacity
- ADHD children persist further into dead ends than typically developing peers (Soppelsa, 1995)

**Formula role:** DP/10 used in InhibitionIndex and GeneralErrorIndex

---

### CHUNK ONT-Class-10
```
chunk_id:      ONT-Class-10
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:GeneralErrorIndex, laby:generalIndexValue, laby:isAboveNorm]
linked_chunks: [BPMN-Task-09, BPMN-GW-03, MAN-Sec-09]
```
**Class:** `laby:GeneralErrorIndex`
**Superclass:** `laby:CompositeIndex`

**Description:** Indice Général d'Erreurs – global error rate per minute.

**Formula:** `GI = [(ΣLC + ΣMD + ΣDP/10) / ΣTT] × 60`

**Data Properties:**
| Property | Type | Description |
|---|---|---|
| `laby:generalIndexValue` | xsd:decimal | Computed GI value |
| `laby:isAboveNorm` | xsd:boolean | TRUE if GI > Mean + 1 SD for age-sex group |

**Normative data (Standard Version):**
- Girls 5-7: M=4.5, SD=2.7 → threshold 7.2
- Boys 5-7: M=5.8, SD=3.3 → threshold 9.1
- Girls 8-11: M=4.3, SD=3.1 → threshold 7.4
- Boys 8-11: M=5.5, SD=3.4 → threshold 8.9
- Girls 12: M=2.9, SD=2.2 → threshold 5.1
- Boys 12: M=3.6, SD=2.2 → threshold 5.8

**Sex effect:** Girls consistently score lower than boys (p<0.0001 at all ages).
**Age effect:** Stable 8-11 years, sharp decrease at 12 years (developmental maturation).

---

### CHUNK ONT-Class-11
```
chunk_id:      ONT-Class-11
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:DelayAversionIndex, laby:delayAversionIndexValue, laby:ImpulsivityProfile]
linked_chunks: [BPMN-Task-09, BPMN-GW-04, MAN-Sec-09]
```
**Class:** `laby:DelayAversionIndex`
**Superclass:** `laby:CompositeIndex`

**Description:** Indice d'Aversion pour le Délai – line-crossing rate per minute.

**Formula:** `DA = (ΣLC / ΣTT) × 60`

**Theoretical model:** Sonuga-Barke (2003) dual-pathway model – delay aversion pathway.

**Normative data (Standard Version):**
- Girls 8-11: M=1.2, SD=1.3 → threshold 2.5
- Boys 8-11: M=2.0, SD=1.8 → threshold 3.8
- Girls 12: M=0.7, SD=0.9 → threshold 1.6
- Boys 12: M=1.1, SD=1.0 → threshold 2.1

**Interpretation:** High DA = child rushes through maze cutting lines. Cannot tolerate the time required for careful tracing. Characteristic of ADHD delay-aversion subtype.

---

### CHUNK ONT-Class-12
```
chunk_id:      ONT-Class-12
source:        ONTOLOGY
element_type:  class
semantic_tags: [laby:InhibitionIndex, laby:inhibitionIndexValue, laby:InhibitionDeficitProfile]
linked_chunks: [BPMN-Task-09, BPMN-GW-05, MAN-Sec-09]
```
**Class:** `laby:InhibitionIndex`
**Superclass:** `laby:CompositeIndex`

**Description:** Indice d'Inhibition – persistence-in-error rate per minute.

**Formula:** `Inhib = ((ΣDP/10) / ΣTT) × 60`

**Theoretical model:** Barkley (1997) behavioural inhibition model.

**Normative data (Standard Version):**
- Girls 8-11: M=1.3, SD=1.0 → threshold 2.3
- Boys 8-11: M=1.5, SD=1.0 → threshold 2.5
- 12 years: lower than 8-11 years (developmental improvement)

**Interpretation:** High Inhib = child persists far into dead ends. Reflects failure of inhibitory control over motor output. Associated with ADHD inhibition pathway.

---

### CHUNK ONT-Rule-01
```
chunk_id:      ONT-Rule-01
source:        ONTOLOGY
element_type:  swrl_rule
semantic_tags: [laby:ImpulsivityProfile, laby:DelayAversionIndex, laby:isAboveNorm]
linked_chunks: [BPMN-GW-04, BPMN-Task-11b, MAN-Sec-09]
```
**SWRL Rule R1 – Impulsivity Profile:**

```
TestSession(?s) ∧ hasDelayAversionIndex(?s, ?dai) ∧ isAboveNorm(?dai, true)
→ leadsToProfile(?s, laby:ImpulsivityProfile)
```

**Plain language:** If the child's Delay Aversion Index exceeds the age-sex normative threshold, classify the session as showing an Impulsivity Profile.

**Clinical action:** Recommend full ADHD evaluation focusing on delay-aversion pathway. Tests: Test d'appariement d'images, Test de Stroop, Trail Making Test Part B.

---

### CHUNK ONT-Rule-02
```
chunk_id:      ONT-Rule-02
source:        ONTOLOGY
element_type:  swrl_rule
semantic_tags: [laby:PlanningDeficitProfile, laby:GeneralErrorIndex, laby:isAboveNorm]
linked_chunks: [BPMN-GW-03, BPMN-Task-11a, MAN-Sec-06]
```
**SWRL Rule R2 – Planning Deficit Profile:**

```
TestSession(?s) ∧ hasGeneralIndex(?s, ?gi) ∧ isAboveNorm(?gi, true)
∧ totalMD(?s, ?md) ∧ swrlb:greaterThan(?md, norm_md_threshold)
→ leadsToProfile(?s, laby:PlanningDeficitProfile)
```

**Plain language:** If the General Error Index is above norm AND the total MD count is elevated, classify as Planning Deficit Profile.

**Clinical action:** Refer for executive function evaluation. Tests: WISC-IV WMI, Wisconsin Card Sorting Test, Tower of London, Blocs de Corsi.

---

### CHUNK ONT-Rule-03
```
chunk_id:      ONT-Rule-03
source:        ONTOLOGY
element_type:  swrl_rule
semantic_tags: [laby:InhibitionDeficitProfile, laby:InhibitionIndex, laby:isAboveNorm]
linked_chunks: [BPMN-GW-05, BPMN-Task-11c, MAN-Sec-07]
```
**SWRL Rule R3 – Inhibition Deficit Profile:**

```
TestSession(?s) ∧ hasInhibitionIndex(?s, ?ii) ∧ isAboveNorm(?ii, true)
→ leadsToProfile(?s, laby:InhibitionDeficitProfile)
```

**Plain language:** If the Inhibition Index exceeds the normative threshold, classify as Inhibition Deficit Profile.

**Clinical action:** Inhibition training protocol (Marquet-Doléac, Soppelsa & Albaret, 2006). Tests: Test d'appariement d'images (inhibition), WCST (flexibility), Blocs de Corsi (working memory).

---

### CHUNK ONT-Rule-04
```
chunk_id:      ONT-Rule-04
source:        ONTOLOGY
element_type:  swrl_rule
semantic_tags: [laby:MixedProfile, laby:ImpulsivityProfile, laby:InhibitionDeficitProfile]
linked_chunks: [BPMN-GW-06, BPMN-Task-12a, MAN-Sec-09]
```
**SWRL Rule R4 – Mixed ADHD Profile:**

```
TestSession(?s) ∧ leadsToProfile(?s, laby:ImpulsivityProfile)
∧ leadsToProfile(?s, laby:InhibitionDeficitProfile)
→ leadsToProfile(?s, laby:MixedProfile)
```

**Plain language:** If both Impulsivity and Inhibition Deficit profiles are flagged, assign Mixed Profile (combined ADHD presentation).

**Clinical action:** Full ADHD evaluation + psychomotor therapy combining inhibition training and delay-aversion management strategies.

---

## ═══════════════════════════════════════════════════════════
## PART C – MANUAL CHUNKS (Laby 5-12 Manual Sections)
## ═══════════════════════════════════════════════════════════

---

### CHUNK MAN-Sec-01
```
chunk_id:      MAN-Sec-01
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:Child, laby:TestSession, laby:AgeGroup]
section_title: "Conditions de passation – Population cible"
linked_chunks: [BPMN-Task-01, ONT-Class-01, ONT-Class-03]
```
**Content:**

The Laby 5-12 is designed for children aged **5 years 0 months to 12 years 11 months**. The standardisation sample comprised **919 children** from public and private schools in rural and urban settings across the Midi-Pyrénées, Aquitaine, and Poitou-Charentes regions of France.

**Age group distribution (standardisation sample):**
| Age | N |
|---|---|
| 5 years (0-5m) | 97 |
| 5 years 6m | 112 |
| 6 years | 104 |
| 7 years | 101 |
| 8 years | 103 |
| 9 years | 101 |
| 10 years | 105 |
| 11 years | 99 |
| 12 years | 97 |
| **Total** | **919** |

**Exclusion criteria for standardisation:** No defined pathology requiring follow-up; no grade repetition.

**Key clinical note:** The test was developed specifically to diagnose ADHD by capturing errors that children with ADHD typically make when confronted with problem-solving tasks in daily life.

---

### CHUNK MAN-Sec-02
```
chunk_id:      MAN-Sec-02
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:ScreeningVersion, laby:StandardVersion, laby:Maze, laby:AngularMaze, laby:CircularMaze]
section_title: "Les deux versions"
linked_chunks: [BPMN-Task-02a, BPMN-Task-02b, ONT-Class-04, ONT-Class-05]
```
**Content:**

A first statistical analysis revealed a clear performance gap between children aged 5-7 and those aged 8-12, leading to two age-specific versions.

**Screening Version (6 mazes):**
- Age 5-7 years: Angular mazes 1-6
- Age 8-12 years: Circular mazes 7-12
- Used as first-line examination in systematic screening contexts

**Standard Version (9 mazes):**
- Age 5-7 years: Mazes 1-9 (angular + circular aerated)
- Age 8-12 years: Mazes 4-12 (angular compact + circular)
- Used in specialised ADHD consultations, longitudinal studies, or treatment monitoring

**Shared mazes:** Both versions share 6 common mazes, facilitating longitudinal follow-up.

**Maze difficulty order:** Angular < Circular; Aerated < Compact

---

### CHUNK MAN-Sec-03
```
chunk_id:      MAN-Sec-03
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:SimpleMaze, laby:BranchingMaze, laby:NegativePrimingMaze]
section_title: "Types de labyrinthes"
linked_chunks: [BPMN-Task-04, ONT-Class-05a, ONT-Class-05b, ONT-Class-05c]
```
**Content:**

Four types of mazes were designed to capture different cognitive-motor difficulties:

**1. Simple Mazes:**
The exit is easily identifiable but not directly accessible. Moderate difficulty. No special traps. First maze in each series. Tests basic planning and motor control.

**2. Branching Mazes (Ramifications – Prospective Functions):**
Long dead-ends with multiple intersections force the child to stop, scan ahead, and make a decision before committing the pencil. Tests capacity to wait and maintain path alternatives in working memory. Second maze in each series.

**3. Negative-Priming Mazes (Amorçage Négatif – Cognitive Flexibility):**
The initial direction the child must take contradicts the direction of the exit. The child is induced to start in a direction that will not lead to the exit. Tests cognitive flexibility and ability to inhibit the initially obvious (but wrong) direction. Third maze in each series.

**4. Combined Mazes (eliminated):**
Mazes combining ramifications and negative priming were eliminated because performance was systematically between the two individual types rather than being the most difficult as expected.

---

### CHUNK MAN-Sec-05
```
chunk_id:      MAN-Sec-05
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:LC_Measure, laby:lcValue, laby:DelayAversionIndex]
section_title: "Les lignes coupées (LC)"
linked_chunks: [BPMN-Task-05, ONT-Class-06, ONT-Rule-01]
```
**Content (verbatim from manual):**

> *"Les lignes coupées (LC) peuvent être le témoin de deux symptômes : (1) la recherche d'un raccourcissement de l'épreuve par une augmentation de la vitesse en diminuant la précision du tracé, (2) l'incapacité à maintenir un contrôle moteur simultanément à la recherche perceptive de la solution du problème. Elles rendent compte de la difficulté du sujet à prendre le temps de trouver le bon chemin et correspondent, pour les enfants TDA/H, au modèle d'aversion pour le délai (Sonuga-Barke)."*

**Counting instruction (verbatim):**
> *"Pour compter une ligne coupée, il faut pouvoir observer un espace entre la limite du chemin et le trait de stylo."*

**Example:** 6 line crossings noted in the example maze.

**Clinical interpretation key:**
- LC = primary indicator of **delay aversion**
- LC = indicator of **motor impulsivity**
- Elevated LC with normal MD/DP → consider **motor control deficit** (DCD) rather than ADHD

---

### CHUNK MAN-Sec-06
```
chunk_id:      MAN-Sec-06
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:MD_Measure, laby:mdValue, laby:PlanningDeficitProfile]
section_title: "Les mauvaises directions (MD)"
linked_chunks: [BPMN-Task-06, ONT-Class-07, ONT-Rule-02]
```
**Content (verbatim from manual):**

> *"Les mauvaises directions (MD) : elles renseignent sur l'absence ou la faible planification initiale."*

> *"Une mauvaise direction est notée dès que le sujet s'engage dans une impasse. Il est dans une impasse lorsque le trait dépasse la limite d'une épaisseur d'un trait de stylo."*

**Example:** 5 wrong directions noted in the example maze.

**Clinical interpretation key:**
- MD = primary indicator of **poor initial planning**
- MD elevated in **branching mazes** (prospective planning required)
- MD reflects failure of the **executive planning component** (Barkley, 1997)
- MD is **not sex-differentiated** (unlike LC): no significant sex effect found

**Normative data (Standard, 8-12 years):**
| Age | N | Mean | SD |
|---|---|---|---|
| 8 yrs | 101 | 17.2 | 7.9 |
| 9 yrs | 103 | 14.8 | 6.8 |
| 10 yrs | 102 | 13.4 | 8.0 |
| 11 yrs | 105 | 13.0 | 5.9 |
| 12 yrs | 103 | 10.1 | 6.3 |

---

### CHUNK MAN-Sec-07
```
chunk_id:      MAN-Sec-07
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:DP_Measure, laby:dpValue, laby:InhibitionDeficitProfile]
section_title: "La distance parcourue en plus (DP)"
linked_chunks: [BPMN-Task-07, ONT-Class-08, ONT-Rule-03]
```
**Content (verbatim from manual):**

> *"La distance parcourue en plus (DP) : les enfants avec TDA/H souffrent de l'absence ou d'un faible niveau d'auto-observation et donc de détection de l'erreur, ils auront alors plus tendance à persister dans les impasses que les enfants tout-venant. Elles rendent compte de la difficulté à inhiber et à modifier un tracé erroné (modèle de Barkley)."*

**Measurement instruction (verbatim):**
> *"Cette distance correspond au nombre de carreaux (cf. transparent de correction quadrillé ou segmenté) parcourus en dehors du trajet conduisant à la sortie... Les aller et retour ne sont comptabilisés qu'une seule fois."*

**Example:** Extra distance of 27 grid squares in the example maze.

**Clinical interpretation key:**
- DP = primary indicator of **poor self-monitoring** and **inhibition failure**
- Large DP = child persists far into dead ends without self-correcting
- DP is **not sex-differentiated**: no significant sex effect
- DP divided by 10 in formulae to equalise weight with LC and MD

---

### CHUNK MAN-Sec-09
```
chunk_id:      MAN-Sec-09
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:GeneralErrorIndex, laby:DelayAversionIndex, laby:InhibitionIndex, laby:CompositeIndex]
section_title: "Calcul des indices"
linked_chunks: [BPMN-Task-09, ONT-Class-10, ONT-Class-11, ONT-Class-12]
```
**Content (verbatim from manual):**

> *"A partir de ces données brutes, différents indices sont calculés : indice général, indice d'inhibition, indice d'aversion."*

> *"L'indice général est le rapport de la somme des erreurs commises sur le temps de réalisation multiplié par 60 pour permettre une comparaison inter-sujets. La valeur des distances en plus est divisée par 10 pour lui donner un poids similaire aux autres erreurs."*
> **Formula:** `Indice général d'erreurs = [(LC + MD + (DP/10)) / TT] × 60`

> *"L'indice d'aversion prend en compte le nombre de lignes coupées et le temps total."*
> **Formula:** `Indice d'aversion pour le délai = (LC / TT) × 60`

> *"L'indice d'inhibition prend en compte la distance en plus et le temps total."*
> **Formula:** `Indice d'inhibition = ((DP/10) / TT) × 60`

**Test-retest reliability (N=91 subjects, Standard Version):**
| Index | Test Mean (SD) | Retest Mean (SD) | p |
|---|---|---|---|
| General Index | 5.4 (3.8) | 5.3 (3.9) | ns |
| Delay Aversion | 2.1 (2.0) | 2.3 (2.1) | ns |
| Inhibition | 1.2 (0.8) | 1.2 (1.0) | ns |

**Note:** The use of indices (rather than raw counts) resolves the well-known test-retest reliability problem of maze tasks mentioned by Porteus (1965) and Krikorian & Bartok (1998).

---

### CHUNK MAN-Sec-10
```
chunk_id:      MAN-Sec-10
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:NormativeThreshold, laby:AgeGroup, laby:Sex, laby:isAboveNorm]
section_title: "Etalonnage – Résultats normatifs"
linked_chunks: [BPMN-Task-10, ONT-Inst-01, ONT-Inst-02, ONT-Inst-03]
```
**Content:**

**Standardisation sample:** N=919 children, ages 5y0m–12y11m, from Midi-Pyrénées, Aquitaine, Poitou-Charentes (France). No pathology, no grade repetition.

**Key statistical findings:**

**Sex effect (consistent across all indices and versions):**
- Girls score systematically lower (fewer errors) than boys at all ages
- Effect significant at p<0.0001 for most measures
- **Implication for interpretation:** Always use sex-stratified norms

**Age effect:**
- 5-7 years: significant improvement with age for LC and TT
- 8-11 years: relatively stable performance
- 12 years: sharp decrease in error indices (developmental maturation)
- **Implication:** 12-year-old norms are distinctly lower than 8-11 year norms

**Test homogeneity (split-half):**
- r=0.76 (p<0.001) for ages 5-7
- r=0.74 (p<0.001) for ages 8-12
- Confirms the instrument measures a single underlying dimension

---

### CHUNK MAN-Sec-11
```
chunk_id:      MAN-Sec-11
source:        MANUAL
element_type:  manual_section
semantic_tags: [laby:ImpulsivityProfile, laby:PlanningDeficitProfile, laby:InhibitionDeficitProfile, laby:MixedProfile]
section_title: "Genèse du Laby 5-12 – Modèle théorique"
linked_chunks: [ONT-Rule-01, ONT-Rule-02, ONT-Rule-03, ONT-Rule-04, BPMN-Task-13]
```
**Content:**

The Laby 5-12 was developed based on the **dual-pathway model** (Sonuga-Barke, 2003) to capture two distinct ADHD phenomena:

**Pathway 1 – Inhibitory Control Deficit (Barkley, 1997):**
> *"L'incapacité à inhiber une réponse motrice erronée ou à persister dans l'erreur."*
- Captured by: **DP** (distance in dead ends) and **Inhibition Index**
- Neurological basis: Prefrontal cortex, orbitofrontal cortex dysfunction
- Associated errors: Large DP, perseveration in dead ends

**Pathway 2 – Delay Aversion (Sonuga-Barke, 1992, 2003):**
> *"La volonté de réduire le temps d'exposition à la tâche sans pouvoir utiliser un temps d'analyse nécessaire à une réalisation correcte."*
- Captured by: **LC** (line crossings) and **Delay Aversion Index**
- Behavioural expression: Child rushes, cuts lines to reduce task duration
- Associated errors: High LC, fast TT but many errors

**Combined presentation (Mixed Profile):**
When both pathways are active, the child shows:
- High LC (delay aversion)
- High DP (inhibition failure)
- Elevated General Error Index
→ Suggests combined ADHD presentation requiring comprehensive evaluation

---

## ═══════════════════════════════════════════════════════════
## PART D – TRIANGULATED SEMANTIC TRIPLETS
## ═══════════════════════════════════════════════════════════

The following triplets link one BPMN chunk + one Ontology chunk + one Manual chunk
into a unified semantic unit for retrieval. These are the core RAG ingestion units.

---

### 🔺 TRIPLET T-01 – Line Crossings (LC)
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-Task-05 | Task: Record LC – counting rules, clinical significance, formula role |
| **ONTOLOGY** | ONT-Class-06 | Class laby:LC_Measure – data properties, theoretical grounding |
| **MANUAL** | MAN-Sec-05 | Verbatim definition, counting instruction, example (6 LC) |

**Shared semantic tags:** `laby:LC_Measure`, `laby:lcValue`, `laby:DelayAversionIndex`, `laby:ImpulsivityProfile`
**RAG use case:** "What does a high LC score mean?" / "How do I count line crossings?" / "What profile does LC indicate?"

---

### 🔺 TRIPLET T-02 – Wrong Directions (MD)
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-Task-06 | Task: Record MD – counting rules, clinical significance |
| **ONTOLOGY** | ONT-Class-07 | Class laby:MD_Measure – formula role, theoretical grounding |
| **MANUAL** | MAN-Sec-06 | Verbatim definition, normative data table, sex effect |

**Shared semantic tags:** `laby:MD_Measure`, `laby:mdValue`, `laby:PlanningDeficitProfile`, `laby:GeneralErrorIndex`
**RAG use case:** "Child has 15 MD at age 9 – is this normal?" / "What does MD tell us about planning?"

---

### 🔺 TRIPLET T-03 – Extra Distance (DP)
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-Task-07 | Task: Record DP – measurement tool, clinical significance |
| **ONTOLOGY** | ONT-Class-08 | Class laby:DP_Measure – inhibition link, formula role |
| **MANUAL** | MAN-Sec-07 | Verbatim definition, example (27 squares), Barkley model link |

**Shared semantic tags:** `laby:DP_Measure`, `laby:dpValue`, `laby:InhibitionDeficitProfile`, `laby:InhibitionIndex`
**RAG use case:** "Child persists 80 squares into dead ends – what does this indicate?"

---

### 🔺 TRIPLET T-04 – Composite Indices
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-Task-09 | Task: Compute GI, DA, Inhib – formulae table |
| **ONTOLOGY** | ONT-Class-10/11/12 | Classes with formula, normative data, isAboveNorm |
| **MANUAL** | MAN-Sec-09 | Verbatim formulae, test-retest reliability data |

**Shared semantic tags:** `laby:GeneralErrorIndex`, `laby:DelayAversionIndex`, `laby:InhibitionIndex`
**RAG use case:** "Compute the indices for: LC=45, MD=18, DP=95, TT=420 seconds"

---

### 🔺 TRIPLET T-05 – Normative Comparison
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-Task-10 | Task: Compare to norms – full normative table |
| **ONTOLOGY** | ONT-Inst-01/02/03 | Normative instances with mean, SD, threshold values |
| **MANUAL** | MAN-Sec-10 | Sex effect, age effect, standardisation sample description |

**Shared semantic tags:** `laby:NormativeThreshold`, `laby:AgeGroup`, `laby:Sex`, `laby:isAboveNorm`
**RAG use case:** "Boy aged 9, GI=9.5 – is this above norm?" / "What are the thresholds for 8-year-old girls?"

---

### 🔺 TRIPLET T-06 – Clinical Profile Assignment
| Source | Chunk ID | Key Content |
|---|---|---|
| **BPMN** | BPMN-GW-03/04/05/06 | Decision gateways with conditions and clinical reasoning |
| **ONTOLOGY** | ONT-Rule-01/02/03/04 | SWRL rules linking index values to clinical profiles |
| **MANUAL** | MAN-Sec-11 | Dual-pathway theoretical model (Barkley + Sonuga-Barke) |

**Shared semantic tags:** `laby:ClinicalProfile`, `laby:ImpulsivityProfile`, `laby:PlanningDeficitProfile`, `laby:InhibitionDeficitProfile`, `laby:MixedProfile`
**RAG use case:** "GI above norm, DA above norm, Inhib normal – what profile?" / "Interpret results for 9-year-old boy with high LC and MD"

---

*End of Enriched Ingestion Chunks – Laby 5-12 RAG Knowledge Base*
*Total chunks: 24 (8 BPMN + 8 Ontology + 8 Manual) | Triangulated triplets: 6*
