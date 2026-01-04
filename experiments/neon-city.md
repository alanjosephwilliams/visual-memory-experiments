# Neon City Visual Narrative

Test for Gemini KV cache persistence / visual memory.

## Prompts (run sequentially)

1. "A lone figure in a long coat stands at the edge of a rain-soaked neon-lit city at night. Cinematic, moody atmosphere."

2. "The figure takes a step forward into the city. Rain intensifies. Same visual style."

3. "Medium shot: the figure walks past a glowing ramen shop, neon signs reflecting in puddles."

4. "Close-up on the figure's face, looking up at the rain. Neon reflections in their eyes."

5. "Wide shot: the figure disappears into the crowd, city stretching into the distance."

## Success Criteria

- Character appearance (coat, silhouette) consistent across frames
- City aesthetic (neon, rain, color palette) maintained
- Feels like frames from the same visual story

## Notes

- Run in a fresh Claude Code session after MCP server loads
- Images save to `sessions/` directory
- Check for "resonance" - unexpected coherence between frames
