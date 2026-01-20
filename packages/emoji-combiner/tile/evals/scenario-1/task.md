# Emoji Pattern Animator

Build an emoji animation framework that generates frame-based animations using pattern transformations and sequence operations.

## Requirements

Your task is to implement a system that creates multi-frame emoji animations by:

1. **Decomposing and Reconstructing Combined Emojis**: Take complex emoji combinations, break them into components, manipulate those components, and reassemble them.

2. **Generating Mathematical Patterns**: Create visual patterns that change frame-by-frame using progression effects (growth/decay patterns, symmetric reflections, alternations).

3. **Working with Thematic Sequences**: Use pre-defined emoji groups to create themed animations.

4. **Creating Composite Frame Effects**: Combine multiple pattern techniques to generate sophisticated animation frames.

## Capabilities

### Component Manipulation

- Given a combined emoji, extract its individual parts [@test](../test/decompose.test.ts)
- Verify whether an emoji is a combination or a single unit [@test](../test/detect.test.ts)

### Pattern Generation

- Create a progression pattern that increases then decreases in intensity (3 frames minimum) [@test](../test/progression.test.ts)
- Generate a symmetric reflection pattern from a sequence [@test](../test/reflection.test.ts)
- Produce an alternating pattern between two elements for a specified count [@test](../test/alternation.test.ts)

### Themed Animations

- Retrieve a thematic emoji sequence by name [@test](../test/themed.test.ts)
- List all available theme names [@test](../test/list-themes.test.ts)

### Composite Frames

- Combine a center element with symmetric surrounding elements [@test](../test/frame.test.ts)
- Create multiple animation frames, each using a different pattern technique (must use at least 2 different patterns) [@test](../test/multi-frame.test.ts)

## Implementation

[@generates](./src/animator.ts)

## API

```typescript { #api }
/**
 * Breaks down a combined emoji into its component parts
 * Returns null if the emoji is not a combination
 */
export function extractComponents(emoji: string): string[] | null;

/**
 * Checks if an emoji is a combination of multiple parts
 */
export function isCombination(emoji: string): boolean;

/**
 * Creates a progression pattern (increasing then decreasing)
 * Returns a single string representing all frames space-separated
 */
export function createProgression(emoji: string, maxIntensity: number): string;

/**
 * Creates a symmetric reflection pattern
 */
export function createReflection(emojis: string[]): string;

/**
 * Creates an alternating pattern
 */
export function createAlternation(emoji1: string, emoji2: string, count: number): string;

/**
 * Gets a themed emoji sequence by name
 */
export function getThemedSequence(themeName: string): string;

/**
 * Gets all available theme names
 */
export function listThemes(): string[];

/**
 * Creates a frame with center element and symmetric borders
 */
export function createFrame(center: string, border: string): string;

/**
 * Generates multiple animation frames using different pattern techniques
 * Each frame should use a different pattern type (progression, reflection, alternation, etc.)
 * Returns an array where each element is one frame
 */
export function generateAnimation(elements: string[], frameCount: number): string[];
```

## Dependencies { .dependencies }

### @emoji-toolkit/combiner { .dependency }

Provides emoji combination and pattern utilities.
