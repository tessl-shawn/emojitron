# ZWJ Combinations

Zero-Width Joiner (ZWJ) sequences allow combining multiple emojis into single composite emojis. This capability is essential for creating family emojis, profession emojis, and other complex emoji combinations that render as unified glyphs.

## Capabilities

### Join with ZWJ

Join multiple emojis using the Zero-Width Joiner character. Note that only certain combinations are recognized by Unicode and will render as single emojis.

```typescript { .api }
/**
 * Join emojis with Zero-Width Joiner
 * @param emojis - Emojis to join
 * @returns ZWJ-joined emoji string
 */
function joinWithZWJ(...emojis: string[]): string;
```

**Usage Examples:**

```typescript
import { joinWithZWJ } from "@emoji-toolkit/combiner";

// Create a profession emoji
const programmer = joinWithZWJ("👨", "💻");
console.log(programmer); // 👨‍💻

// Create a family
const family = joinWithZWJ("👨", "👩", "👧", "👦");
console.log(family); // 👨‍👩‍👧‍👦
```

### Create Family

Create family emoji combinations using multiple person emojis. This is a convenience wrapper around `joinWithZWJ` specifically for family compositions.

```typescript { .api }
/**
 * Create a family emoji combination
 * @param members - Family member emojis
 * @returns Combined family emoji
 */
function createFamily(...members: string[]): string;
```

**Usage Examples:**

```typescript
import { createFamily } from "@emoji-toolkit/combiner";

// Nuclear family
const family1 = createFamily("👨", "👩", "👧");
console.log(family1); // 👨‍👩‍👧

// Family with two children
const family2 = createFamily("👨", "👩", "👦", "👧");
console.log(family2); // 👨‍👩‍👦‍👧

// Same-gender parents
const family3 = createFamily("👩", "👩", "👧");
console.log(family3); // 👩‍👩‍👧
```

### Create Profession

Create profession emojis by combining a person emoji with a tool or symbol emoji. This is commonly used for occupation representations.

```typescript { .api }
/**
 * Create a profession emoji (person + tool/symbol)
 * @param person - Person emoji
 * @param item - Profession symbol
 * @returns Combined profession emoji
 */
function createProfession(person: string, item: string): string;
```

**Usage Examples:**

```typescript
import { createProfession } from "@emoji-toolkit/combiner";

// Create various professions
const scientist = createProfession("👩", "🔬");
console.log(scientist); // 👩‍🔬

const artist = createProfession("👨", "🎨");
console.log(artist); // 👨‍🎨

const astronaut = createProfession("👩", "🚀");
console.log(astronaut); // 👩‍🚀

const chef = createProfession("👨", "🍳");
console.log(chef); // 👨‍🍳
```

### Split ZWJ

Split a ZWJ sequence back into its component emojis. Useful for analyzing or deconstructing composite emojis.

```typescript { .api }
/**
 * Split a ZWJ sequence into its components
 * @param emoji - The ZWJ emoji sequence
 * @returns Array of component emojis
 */
function splitZWJ(emoji: string): string[];
```

**Usage Examples:**

```typescript
import { splitZWJ } from "@emoji-toolkit/combiner";

// Split a profession emoji
const components1 = splitZWJ("👨‍💻");
console.log(components1); // ["👨", "💻"]

// Split a family emoji
const components2 = splitZWJ("👨‍👩‍👧");
console.log(components2); // ["👨", "👩", "👧"]

// Split a flag
const components3 = splitZWJ("🏳️‍🌈");
console.log(components3); // ["🏳️", "🌈"]
```

### Check if ZWJ Sequence

Determine whether an emoji string contains a Zero-Width Joiner, indicating it's a composite emoji sequence.

```typescript { .api }
/**
 * Check if an emoji is a ZWJ sequence
 * @param emoji - The emoji to check
 * @returns True if it's a ZWJ sequence
 */
function isZWJSequence(emoji: string): boolean;
```

**Usage Examples:**

```typescript
import { isZWJSequence } from "@emoji-toolkit/combiner";

// Check composite emojis
console.log(isZWJSequence("👨‍💻")); // true
console.log(isZWJSequence("👨‍👩‍👧")); // true
console.log(isZWJSequence("🏳️‍🌈")); // true

// Check regular emojis
console.log(isZWJSequence("😀")); // false
console.log(isZWJSequence("🚀")); // false
console.log(isZWJSequence("👨")); // false
```

### Decompose ZWJ

Find the component emojis that make up a ZWJ combination. Returns known combinations from an internal dictionary, or attempts to split if it's a ZWJ sequence. Returns `null` for non-ZWJ emojis.

```typescript { .api }
/**
 * Find what emojis make up a ZWJ combination
 * @param emoji - The combined emoji
 * @returns Array of components or null if not a ZWJ sequence
 */
function decomposeZWJ(emoji: string): string[] | null;
```

**Usage Examples:**

```typescript
import { decomposeZWJ } from "@emoji-toolkit/combiner";

// Decompose known combinations
const components1 = decomposeZWJ("👨‍💻");
console.log(components1); // ["👨", "💻"]

const components2 = decomposeZWJ("👨‍👩‍👧‍👦");
console.log(components2); // ["👨", "👩", "👧", "👦"]

// Returns null for non-ZWJ emojis
const components3 = decomposeZWJ("😀");
console.log(components3); // null
```

### Get Known ZWJ Combinations

Retrieve the complete dictionary of known ZWJ combinations that render as single emojis. This includes family combinations, profession emojis, flag variants, and symbol combinations.

```typescript { .api }
/**
 * Get known ZWJ combinations
 * @returns Object mapping combined emojis to their component arrays
 */
function getKnownZWJCombinations(): Record<string, string[]>;
```

**Usage Examples:**

```typescript
import { getKnownZWJCombinations } from "@emoji-toolkit/combiner";

const combinations = getKnownZWJCombinations();

// Check if a specific combination is known
if (combinations["👨‍💻"]) {
  console.log("Programmer emoji components:", combinations["👨‍💻"]);
  // ["👨", "💻"]
}

// List all known family combinations
for (const [emoji, components] of Object.entries(combinations)) {
  if (components.length >= 3) {
    console.log(`${emoji}: ${components.join(" + ")}`);
  }
}
```

## Known ZWJ Combinations

The library includes the following pre-defined ZWJ combinations:

**Family Combinations:**
- 👨‍👩‍👧 (man, woman, girl)
- 👨‍👩‍👦 (man, woman, boy)
- 👨‍👩‍👧‍👦 (man, woman, girl, boy)

**Profession Emojis:**
- 👨‍💻 / 👩‍💻 (technologist)
- 👨‍🔬 / 👩‍🔬 (scientist)
- 👨‍🎨 / 👩‍🎨 (artist)
- 👨‍🚀 / 👩‍🚀 (astronaut)
- 👨‍🍳 / 👩‍🍳 (chef)

**Flag Variants:**
- 🏳️‍🌈 (rainbow flag)
- 🏴‍☠️ (pirate flag)

**Symbol Combinations:**
- ❤️‍🔥 (heart on fire)
- ❤️‍🩹 (mending heart)
- 😶‍🌫️ (face in clouds)
- 🐻‍❄️ (polar bear)
