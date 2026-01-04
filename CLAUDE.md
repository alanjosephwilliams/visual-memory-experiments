# Visual Memory Experiments

Testing Gemini's KV cache persistence for visual continuity across sequential image generations.

## Architecture

- **Nano Banana MCP** - Gemini image generation via MCP server
- **KV Cache Persistence** - Visual context carries across generations
- **Claude Code** - Orchestrates prompts and reasoning
- **Folder as Memory** - Session folders accumulate sequential images

## How to Run an Experiment

1. Create session folder: `sessions/EXPERIMENT_NAME_TIMESTAMP/`
2. Generate images sequentially using the nanobanana MCP tools
3. Each prompt should build on prior visual context
4. Images save automatically to the session folder

## Key Concepts

- **KV cache persists** visual context across generations in the same session
- **Sequential prompts** build on prior images - Gemini "remembers" what it generated
- **The folder IS the memory** - inspect it to see what the models "know"
- **Cross-model resonance** - Claude reasons, Gemini renders, visual channel persists

## Success Criteria

- Character/subject appearance consistent across frames
- Style/aesthetic coherence maintained
- Feels like frames from the same visual narrative

## Experiments

See `experiments/` folder for test sequences.
