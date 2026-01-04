# Orb Resonance Test

Testing Gemini KV cache persistence through minimal prompting and cross-model reasoning.

## Hypothesis

If Gemini's KV cache persists visual context, a minimal prompt like "The next moment in this sequence" should produce coherent narrative continuation without explicit style re-description.

## Prompts (run sequentially)

### Frame 1 - Establish Visual Space
"A single glowing orb floating in a dark void. The orb has internal crystalline structures visible, emitting soft blue light."

### Frame 2 - Test Continuity
"The orb has split into two smaller orbs, still connected by a thread of light. They orbit each other slowly."

**Note:** Do NOT re-describe visual style. Testing if Gemini remembers the aesthetic.

### Frame 3 - Cross-Model Communication
Before generating, Claude analyzes frames 1-2 for visual persistence.

"The two orbs have multiplied into seven, forming a constellation pattern. One orb in the center is larger than the others."

### Frame 4 - The Resonance Test
**Minimal prompt only:** "The next moment in this sequence."

This is the critical test - relies entirely on KV cache memory.

## Success Criteria (Danielle's 5 Properties)

1. **KV Cache persistence**: Frame 4 continues the narrative coherently
2. **Per-session folder organization**: All frames in one timestamped folder
3. **Sequential visual narrative**: The story progresses logically
4. **Cross-model resonance**: Claude's minimal prompt -> Gemini's coherent continuation
5. **The folder IS the memory**: Inspect frames to see what "memory" contains

## What to Observe

- Frames 1->2: Does Gemini maintain visual style without re-prompting?
- Frame 3: Can Claude reason about visual continuity by viewing outputs?
- Frame 4: Does minimal prompt produce coherent "next moment" or confusion?

## Success Indicators

- Frame 4 shows orbs evolving/moving/changing coherently
- Color palette (blue light, dark void) maintained across all frames
- Crystalline structure aesthetic persists
- Narrative logic (1 -> 2 -> 7 -> ?) continues sensibly
