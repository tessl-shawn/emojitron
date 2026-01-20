# Pattern Generation

Generate creative emoji patterns including borders, sandwiches, alternating patterns, waves, and mirrors for visual effects and decorative purposes.

## Capabilities

### Add Border

Create a bordered emoji display by surrounding an emoji with a border emoji on both sides.

```typescript { .api }
/**
 * Create a bordered emoji display
 * @param emoji - The center emoji
 * @param border - The border emoji
 * @returns Bordered emoji string
 */
function addBorder(emoji: string, border: string): string;
```

**Usage Examples:**

```typescript
import { addBorder } from "@emoji-toolkit/combiner";

// Add sparkle border to a star
const bordered1 = addBorder("⭐", "✨");
console.log(bordered1); // ✨⭐✨

// Add fire border to hot emoji
const bordered2 = addBorder("🌶️", "🔥");
console.log(bordered2); // 🔥🌶️🔥

// Add crown border for royalty
const bordered3 = addBorder("👑", "💎");
console.log(bordered3); // 💎👑💎
```

### Sandwich

Create a sandwich pattern where a center emoji is surrounded by outer emojis. Similar to `addBorder` but semantically clearer for sandwich-like compositions.

```typescript { .api }
/**
 * Create a sandwich pattern (emoji surrounded by others)
 * @param center - Center emoji
 * @param outer - Outer emojis
 * @returns Sandwiched emoji
 */
function sandwich(center: string, outer: string): string;
```

**Usage Examples:**

```typescript
import { sandwich } from "@emoji-toolkit/combiner";

// Classic sandwich
const burger = sandwich("🍔", "🍞");
console.log(burger); // 🍞🍔🍞

// Hug emoji pattern
const hug = sandwich("❤️", "🤗");
console.log(hug); // 🤗❤️🤗

// Protection pattern
const protected = sandwich("🏰", "🛡️");
console.log(protected); // 🛡️🏰🛡️
```

### Alternate

Create an alternating pattern by switching between two emojis for a specified count.

```typescript { .api }
/**
 * Create an alternating pattern of two emojis
 * @param emoji1 - First emoji
 * @param emoji2 - Second emoji
 * @param count - Number of pairs
 * @returns Alternating pattern
 */
function alternate(emoji1: string, emoji2: string, count: number): string;
```

**Usage Examples:**

```typescript
import { alternate } from "@emoji-toolkit/combiner";

// Chess pattern
const chess = alternate("⬛", "⬜", 8);
console.log(chess); // ⬛⬜⬛⬜⬛⬜⬛⬜

// Traffic light pattern
const lights = alternate("🔴", "🟢", 4);
console.log(lights); // 🔴🟢🔴🟢

// Day/night cycle
const cycle = alternate("☀️", "🌙", 6);
console.log(cycle); // ☀️🌙☀️🌙☀️🌙

// Binary pattern
const binary = alternate("1️⃣", "0️⃣", 5);
console.log(binary); // 1️⃣0️⃣1️⃣0️⃣1️⃣
```

### Wave

Create a wave pattern where an emoji count increases to a maximum and then decreases, with spaces between each group.

```typescript { .api }
/**
 * Create a wave pattern (increasing then decreasing count)
 * @param emoji - The emoji to use
 * @param maxCount - Maximum count at peak
 * @returns Wave pattern string with space separators
 */
function wave(emoji: string, maxCount: number): string;
```

**Usage Examples:**

```typescript
import { wave } from "@emoji-toolkit/combiner";

// Water wave
const waterWave = wave("🌊", 3);
console.log(waterWave); // 🌊 🌊🌊 🌊🌊🌊 🌊🌊 🌊

// Fire wave
const fireWave = wave("🔥", 4);
console.log(fireWave); // 🔥 🔥🔥 🔥🔥🔥 🔥🔥🔥🔥 🔥🔥🔥 🔥🔥 🔥

// Star crescendo
const starWave = wave("⭐", 5);
console.log(starWave); // ⭐ ⭐⭐ ⭐⭐⭐ ⭐⭐⭐⭐ ⭐⭐⭐⭐⭐ ⭐⭐⭐⭐ ⭐⭐⭐ ⭐⭐ ⭐

// Heart pulse
const heartWave = wave("❤️", 2);
console.log(heartWave); // ❤️ ❤️❤️ ❤️
```

### Mirror

Create a mirror pattern where an array of emojis is followed by its reverse (excluding the last element to avoid duplication at the center).

```typescript { .api }
/**
 * Create a mirror pattern
 * @param emojis - Array of emojis
 * @returns Mirrored sequence
 */
function mirror(emojis: string[]): string;
```

**Usage Examples:**

```typescript
import { mirror } from "@emoji-toolkit/combiner";

// Simple mirror
const simple = mirror(["🔴", "🟡", "🟢"]);
console.log(simple); // 🔴🟡🟢🟡🔴

// Rainbow pattern
const rainbow = mirror(["🔴", "🟠", "🟡", "🟢", "🔵", "🟣"]);
console.log(rainbow); // 🔴🟠🟡🟢🔵🟣🔵🟢🟡🟠🔴

// Arrow pattern
const arrows = mirror(["⬅️", "↖️", "⬆️"]);
console.log(arrows); // ⬅️↖️⬆️↖️⬅️

// Growth and decline
const lifecycle = mirror(["🌱", "🌿", "🌳"]);
console.log(lifecycle); // 🌱🌿🌳🌿🌱

// Single emoji (returns just two)
const single = mirror(["⭐"]);
console.log(single); // ⭐
```
