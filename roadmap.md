# Visual Memory Experiments Roadmap

## What We've Learned So Far

### Experiment 1: KV Cache Persistence (Neon City)
- **Result:** KV cache does NOT persist across sequential API calls
- **Character consistency failed** without explicit image input
- **Aesthetic coherence partially maintained** (mood, color palette drifted but stayed in genre)

### Experiment 2: Orb Resonance Test
- **Without image-to-image:** Complete failure - "next moment" prompt produced unrelated content (knight fighting dragon)
- **With image-to-image:** Strong success - visual continuity maintained, minimal prompts produced coherent continuations
- **Key insight:** The folder becomes memory through explicit image chaining, not implicit KV cache

### Experiment 3: Visual Iteration Loop
- **Concept:** "Emergence" - complex patterns from simple rules
- **Result:** Visual externalization helped Claude refine understanding through 4 iterations
- **Key insight:** Visual vocabulary matters - wrong metaphor (fluid) vs right metaphor (network graph)
- **Discovery:** Generating, viewing, and critiquing creates a cognitive feedback loop

---

## Next Experiments: Visual Thinking Track

These experiments build on the discovery that Claude can use image generation as a cognitive tool.

### 1. Visual Problem Solving
**Question:** Can Claude solve spatial/geometric problems better by generating and viewing images?

**Protocol:**
1. Give Claude a spatial problem it can't easily solve through text reasoning
2. Let Claude generate visualizations to explore the problem space
3. Claude views outputs, adjusts approach, generates again
4. Compare solution quality to text-only reasoning

**Test Problems:**
- "Arrange 7 circles so each touches exactly 3 others"
- "Design a floor plan with these constraints: [list]"
- "What's the 5th shape in this visual pattern?" (provide first 4)
- "How would you pack these irregular shapes into a rectangle?"

**Success Criteria:**
- Claude uses visual output to discover solutions it couldn't find textually
- Visual exploration reveals constraints or possibilities Claude hadn't considered

---

### 2. Visual Debugging / Explanation
**Question:** Can Claude explain complex systems better by visualizing them step by step?

**Protocol:**
1. Give Claude something complex to explain (algorithm, system architecture, concept)
2. Claude generates a sequence of images showing the explanation
3. Each frame builds on the previous (image-to-image)
4. Evaluate: Is the visual explanation clearer than text alone?

**Test Cases:**
- "Visualize how a neural network learns" (4-5 frames)
- "Show how recursion works" (function calling itself)
- "Explain how git branching works visually"
- "Visualize the TCP handshake"

**Success Criteria:**
- Visual sequence captures something hard to explain in text
- Viewer can follow the concept through the image sequence
- Claude's own understanding deepens through the visualization process

---

### 3. Concept Comparison Through Images
**Question:** Can Claude clarify the difference between similar concepts by visualizing each?

**Protocol:**
1. Give Claude two related but distinct concepts
2. Claude generates a visualization for each
3. Claude analyzes: what visual differences emerged?
4. Do the differences reveal something about the conceptual distinction?

**Test Pairs:**
- "Complexity" vs "Complication"
- "Recursion" vs "Iteration"
- "Emergence" vs "Design"
- "Learning" vs "Memorization"

**Success Criteria:**
- Visual differences reveal conceptual differences
- Claude articulates distinctions more precisely after visualization
- The images themselves become useful reference artifacts

---

### 4. Visual Brainstorming
**Question:** Can Claude explore a design space more effectively by generating variations?

**Protocol:**
1. Give Claude a design brief with constraints
2. Claude generates 4-5 different approaches as images
3. Claude analyzes tradeoffs visible in each approach
4. Iterate on the most promising direction

**Test Briefs:**
- "Design a logo for a company about connection"
- "Visualize 5 different ways to represent 'growth'"
- "Show 4 UI layouts for this feature"
- "Generate 5 moods for a game about solitude"

**Success Criteria:**
- Visual exploration reveals options Claude wouldn't have listed textually
- Seeing the variations helps Claude reason about tradeoffs
- Final selection is informed by visual analysis

---

### 5. Visual Memory Accumulation
**Question:** Can Claude build up a "visual context" that informs subsequent reasoning?

**Protocol:**
1. Generate a sequence of related images (5-10)
2. Each image adds to a "world" or "story"
3. Later prompts reference the accumulated visual context
4. Test: Can Claude make decisions based on what's been established visually?

**Test Scenario:**
- Build a character across 5 images (appearance, environment, objects, relationships)
- Ask Claude to predict what this character would do in a new situation
- See if Claude's reasoning references the visual context

**Success Criteria:**
- Visual context accumulates coherently
- Claude's reasoning demonstrates awareness of visual history
- The folder of images becomes a queryable "memory"

---

## Other Directions to Explore Later

These were considered but not yet tested.

### A. Cross-Model Resonance Studies
**Question:** When Claude prompts and Gemini renders, what "unexpected coherence" emerges?

**Ideas:**
- Have Claude give minimal/ambiguous prompts, analyze what Gemini "chooses"
- Look for patterns in how Gemini interprets Claude's language
- Test if Claude can learn to predict Gemini's visual interpretations
- Explore the "resonance" between language model and image model

---

### B. Visual Chain-of-Thought
**Question:** Can Claude "show its work" visually instead of textually?

**Protocol:**
- Give Claude a problem
- Instead of text-based reasoning, Claude generates frames:
  - Frame 1: Problem state
  - Frame 2: First transformation
  - Frame 3: Intermediate state
  - Frame 4: Solution
- Evaluate if visual CoT reveals different reasoning than text CoT

---

### C. Adversarial Visual Consistency
**Question:** How robust is visual continuity under adversarial prompts?

**Protocol:**
- Establish a visual scene with specific elements
- Prompt for changes that should break consistency ("make the red car blue")
- See how much of the scene survives, what breaks
- Map the "fragility boundaries" of visual memory

---

### D. Multi-Concept Visualization
**Question:** Can Claude visualize relationships between 3+ concepts simultaneously?

**Protocol:**
- Give Claude 3-4 related concepts
- Claude generates a single image showing their relationships
- Analyze: Does the spatial arrangement reveal conceptual structure?
- Test with: competing concepts, hierarchical concepts, complementary concepts

---

### E. Visual Analogy
**Question:** Can Claude use images to reason by analogy?

**Protocol:**
- Give Claude a concept in domain A
- Ask Claude to visualize an analogy in domain B
- Test if the visual analogy reveals structural similarities
- Example: "Visualize 'technical debt' as a physical building"

---

### F. Iterative World-Building
**Question:** Can Claude and human collaboratively build a visual world?

**Protocol:**
- Human provides initial seed ("a city at dusk")
- Claude generates, human reacts ("more neon, less realistic")
- Claude regenerates, conversation continues
- Build up a rich visual world through dialogue
- Test: Does the world develop emergent consistency?

---

## Technical Discoveries

### What Works
- **Image-to-image chaining** maintains visual continuity effectively
- **Explicit image input** is necessary for memory (KV cache doesn't persist)
- **Breaking from continuity** sometimes necessary to escape bad metaphors
- **1:1 and 16:9 aspect ratios** work well for different purposes
- **Network/graph visual vocabulary** effective for abstract concepts

### What Doesn't Work
- **KV cache persistence** across API calls - doesn't happen
- **"Same style" in prompts** without image input - ignored
- **Fluid/cosmic metaphors** for discrete phenomena
- **Relying on implicit memory** - must be explicit

### Tools and Techniques
- `inputImagePath` - critical for visual continuity
- `maintainCharacterConsistency` - helps but not sufficient alone
- Viewing outputs in sequence reveals drift
- Session folders as "visual memory" containers

---

## Proposed Experiment Sequence

**Phase 1: Visual Cognition (Current)**
1. ✅ Visual Iteration Loop (completed)
2. Visual Problem Solving
3. Visual Debugging/Explanation

**Phase 2: Visual Communication**
4. Concept Comparison
5. Visual Brainstorming
6. Visual Analogy

**Phase 3: Visual Memory**
7. Visual Memory Accumulation
8. Iterative World-Building
9. Adversarial Visual Consistency

**Phase 4: Cross-Model Understanding**
10. Cross-Model Resonance Studies
11. Visual Chain-of-Thought
12. Multi-Concept Visualization

---

## Open Questions

1. **Does visual externalization genuinely improve Claude's reasoning, or just its communication?**
2. **What concepts are best suited to visual thinking vs text thinking?**
3. **Can Claude develop "visual intuition" through repeated generation and viewing?**
4. **Is there a "visual vocabulary" that Claude naturally gravitates toward?**
5. **How does the Claude→Gemini→Claude loop compare to a single multimodal model?**
6. **Can visual artifacts serve as persistent memory across conversations?**

---

## Session Archive

| Session | Experiment | Key Finding |
|---------|------------|-------------|
| `neon-city-20260103-221801` | Character consistency | KV cache doesn't persist |
| `visual_memory_test-20260103-223750` | Orb resonance (no img2img) | Minimal prompts fail without context |
| `orb-img2img-20260103-224237` | Orb resonance (with img2img) | Image chaining works |
| `visual-iteration-20260103-225120` | Visual iteration loop | Visual thinking is real cognitive tool |
