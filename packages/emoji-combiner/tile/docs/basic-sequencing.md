# Basic Sequencing

Create custom emoji sequences with configurable separators for flexible emoji combinations.

## Capabilities

### Sequence

Combine an array of emojis into a single string with an optional separator. This provides full control over emoji ordering and spacing.

```typescript { .api }
/**
 * Combine emojis into a sequence with optional separator
 * @param emojis - Array of emojis
 * @param separator - Optional separator between emojis (default: "")
 * @returns Combined sequence
 */
function sequence(emojis: string[], separator?: string): string;
```

**Usage Examples:**

```typescript
import { sequence } from "@emoji-toolkit/combiner";

// Basic concatenation (no separator)
const stars = sequence(["⭐", "🌟", "✨", "💫"]);
console.log(stars); // ⭐🌟✨💫

// With space separator
const spaced = sequence(["🌙", "⭐", "🌟"], " ");
console.log(spaced); // 🌙 ⭐ 🌟

// With custom separator
const arrows = sequence(["🏠", "🏢", "🏪", "🏫"], " → ");
console.log(arrows); // 🏠 → 🏢 → 🏪 → 🏫

// Create a progress indicator
const progress = sequence(["✅", "✅", "✅", "⬜", "⬜"], " ");
console.log(progress); // ✅ ✅ ✅ ⬜ ⬜

// Combine different emoji types
const weather = sequence(["☀️", "🌤️", "⛅", "🌥️", "☁️"]);
console.log(weather); // ☀️🌤️⛅🌥️☁️

// Use with newline separator for vertical layout
const vertical = sequence(["🔴", "🟡", "🟢"], "\n");
console.log(vertical);
// 🔴
// 🟡
// 🟢

// Dynamic sequence from user input
const favorites = ["🍕", "🍔", "🌮"];
const menu = sequence(favorites, " | ");
console.log(menu); // 🍕 | 🍔 | 🌮
```
