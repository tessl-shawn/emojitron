# Emoji Combiner

Emoji Combiner is a TypeScript library that provides comprehensive emoji manipulation capabilities. It enables combining emojis using Zero-Width Joiner (ZWJ) sequences to create family emojis and profession emojis, splitting ZWJ sequences into components, generating creative emoji patterns, and working with preset emoji sequences. The library is designed for applications requiring sophisticated emoji composition including chat apps, social media tools, creative text formatting, and emoji-enhanced user interfaces.

## Package Information

- **Package Name**: @emoji-toolkit/combiner
- **Package Type**: npm
- **Language**: TypeScript
- **Installation**: `npm install @emoji-toolkit/combiner`

## Core Imports

```typescript
import {
  joinWithZWJ,
  createFamily,
  createProfession,
  splitZWJ,
  isZWJSequence,
  decomposeZWJ,
  getKnownZWJCombinations,
  getPresetSequence,
  getAvailablePresets,
  sequence,
  addBorder,
  sandwich,
  alternate,
  wave,
  mirror,
  addEmojiStyle,
  bulletList
} from "@emoji-toolkit/combiner";
```

For CommonJS:

```javascript
const {
  joinWithZWJ,
  createFamily,
  // ... other functions
} = require("@emoji-toolkit/combiner");
```

## Basic Usage

```typescript
import {
  createFamily,
  createProfession,
  getPresetSequence,
  wave,
  bulletList
} from "@emoji-toolkit/combiner";

// Create family emojis
const family = createFamily("👨", "👩", "👧");
console.log(family); // 👨‍👩‍👧

// Create profession emojis
const scientist = createProfession("👩", "🔬");
console.log(scientist); // 👩‍🔬

// Use preset sequences
const moonPhases = getPresetSequence("moon");
console.log(moonPhases); // 🌑🌒🌓🌔🌕🌖🌗🌘

// Create creative patterns
const wavePattern = wave("🌊", 3);
console.log(wavePattern); // 🌊 🌊🌊 🌊🌊🌊 🌊🌊 🌊

// Format text with emoji bullets
const tasks = bulletList("✅", ["Complete docs", "Write tests"]);
console.log(tasks);
// ✅ Complete docs
// ✅ Write tests
```

## Architecture

Emoji Combiner is organized around three core concepts:

- **ZWJ Manipulation**: Low-level utilities for working with Zero-Width Joiner sequences, the Unicode mechanism that combines multiple emojis into single composite glyphs. This includes functions for creating, splitting, and analyzing ZWJ sequences like family emojis and profession emojis.

- **Creative Patterns**: High-level pattern generation functions that create visual effects and decorative arrangements. These functions operate on emoji strings to produce borders, alternating patterns, waves, mirrors, and other creative compositions.

- **Utilities**: Supporting functionality including preset sequences (pre-built thematic emoji collections), basic sequencing with custom separators, styling controls (variation selectors), and text formatting helpers.

The library provides both primitive operations (like `joinWithZWJ`) and convenient wrappers (like `createFamily` and `createProfession`) to accommodate different use cases from low-level emoji manipulation to high-level creative applications.

## Capabilities

### ZWJ Combination

Create and manipulate Zero-Width Joiner (ZWJ) emoji sequences that render as single emojis, including family combinations and profession emojis.

```typescript { .api }
function joinWithZWJ(...emojis: string[]): string;
function createFamily(...members: string[]): string;
function createProfession(person: string, item: string): string;
function splitZWJ(emoji: string): string[];
function isZWJSequence(emoji: string): boolean;
function decomposeZWJ(emoji: string): string[] | null;
function getKnownZWJCombinations(): Record<string, string[]>;
```

[ZWJ Combinations](./zwj-combinations.md)

### Preset Sequences

Access pre-built emoji sequences for common themes including love, weather, moon phases, time, growth, fire, ocean, space, food, and celebration.

```typescript { .api }
function getPresetSequence(preset: "love" | "weather" | "moon" | "time" | "growth" | "fire" | "ocean" | "space" | "food" | "celebration"): string;
function getAvailablePresets(): string[];
```

[Preset Sequences](./preset-sequences.md)

### Basic Sequencing

Create custom emoji sequences with configurable separators for flexible emoji combinations.

```typescript { .api }
function sequence(emojis: string[], separator?: string): string;
```

[Basic Sequencing](./basic-sequencing.md)

### Pattern Generation

Generate creative emoji patterns including borders, sandwiches, alternating patterns, waves, and mirrors for visual effects.

```typescript { .api }
function addBorder(emoji: string, border: string): string;
function sandwich(center: string, outer: string): string;
function alternate(emoji1: string, emoji2: string, count: number): string;
function wave(emoji: string, maxCount: number): string;
function mirror(emojis: string[]): string;
```

[Pattern Generation](./pattern-generation.md)

### Styling

Apply variation selectors to control emoji rendering style.

```typescript { .api }
function addEmojiStyle(char: string): string;
```

[Styling](./styling.md)

### Formatting

Format text content with emoji elements for enhanced presentation.

```typescript { .api }
function bulletList(emoji: string, items: string[]): string;
```

[Formatting](./formatting.md)
