# Product Guidelines

## Prose Style & Tone
- **Technical & Detailed:** Use precise engineering terms and provide exhaustive details when describing profiling metrics or internal behaviors. The language should be highly specific to React internals (e.g., fiber nodes, render phases) and system-level performance.

## Output Formatting
- **Rich Colorized Tables:** By default, display profiling results using visually appealing, formatted tables with ANSI colors. This helps developers quickly differentiate between critical bottlenecks and healthy performance metrics.

## Error Handling UX
- **Simple Messages:** When errors or invalid usage occur, present short, clear messages indicating exactly what went wrong without unnecessary clutter or excessive stack traces.

## Documentation Standards
- **Inline Help Only:** The primary documentation approach is self-contained help commands (`--help`, `-h`). All essential usage instructions, flag descriptions, and examples must be embedded directly within the CLI executable for immediate access.