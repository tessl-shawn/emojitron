# Preset Sequences

Pre-built emoji sequences for common themes and concepts. These presets provide ready-to-use emoji combinations that work well together visually and thematically.

## Capabilities

### Get Preset Sequence

Retrieve a preset emoji sequence by name. Returns an empty string if the preset doesn't exist.

```typescript { .api }
/**
 * Create an emoji sequence from preset
 * @param preset - Name of the preset
 * @returns The emoji sequence or empty string if not found
 */
function getPresetSequence(
  preset: "love" | "weather" | "moon" | "time" | "growth" | "fire" | "ocean" | "space" | "food" | "celebration"
): string;
```

**Usage Examples:**

```typescript
import { getPresetSequence } from "@emoji-toolkit/combiner";

// Get various preset sequences
const love = getPresetSequence("love");
console.log(love); // 💕💖💗💓💞

const moonPhases = getPresetSequence("moon");
console.log(moonPhases); // 🌑🌒🌓🌔🌕🌖🌗🌘

const weather = getPresetSequence("weather");
console.log(weather); // ☀️🌤️⛅🌥️☁️🌧️⛈️🌩️

const space = getPresetSequence("space");
console.log(space); // 🌍🌎🌏🌙⭐🌟💫🚀🛸👽

// Returns empty string for unknown presets
const unknown = getPresetSequence("nonexistent" as any);
console.log(unknown); // ""
```

### Get Available Presets

Retrieve a list of all available preset names. Useful for displaying options to users or validating preset names.

```typescript { .api }
/**
 * Get all available preset names
 * @returns Array of preset names
 */
function getAvailablePresets(): string[];
```

**Usage Examples:**

```typescript
import { getAvailablePresets, getPresetSequence } from "@emoji-toolkit/combiner";

// List all available presets
const presets = getAvailablePresets();
console.log(presets);
// ["love", "weather", "moon", "time", "growth", "fire", "ocean", "space", "food", "celebration"]

// Display all presets with their sequences
presets.forEach(preset => {
  const sequence = getPresetSequence(preset as any);
  console.log(`${preset}: ${sequence}`);
});

// Check if a specific preset exists
const hasOceanPreset = getAvailablePresets().includes("ocean");
console.log(hasOceanPreset); // true
```

## Available Presets

### love
Romantic and affectionate heart emojis
```
💕💖💗💓💞
```

### weather
Weather progression from sunny to stormy
```
☀️🌤️⛅🌥️☁️🌧️⛈️🌩️
```

### moon
Complete moon phase cycle
```
🌑🌒🌓🌔🌕🌖🌗🌘
```

### time
Clock faces showing hours
```
🕐🕑🕒🕓🕔🕕🕖🕗🕘🕙🕚🕛
```

### growth
Plant growth stages
```
🌱🌿🌳
```

### fire
Fire and energy emojis
```
🔥💥✨⚡
```

### ocean
Ocean life and marine themes
```
🌊🐚🐠🐟🦈🐙
```

### space
Space and astronomy themes
```
🌍🌎🌏🌙⭐🌟💫🚀🛸👽
```

### food
Diverse food emojis
```
🍕🍔🌮🌯🥗🍜🍣🍱
```

### celebration
Party and celebration emojis
```
🎉🎊🎈🎁🥳🎂🍰
```
