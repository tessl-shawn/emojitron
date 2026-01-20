# Styling

Apply variation selectors to control emoji rendering style. Variation selectors are special Unicode characters that modify how the preceding character is displayed.

## Capabilities

### Add Emoji Style

Add Variation Selector-16 (VS16) to a character to ensure it renders in emoji style rather than text style. This is particularly useful for characters that can render in both text and emoji forms (like ☀ vs ☀️).

```typescript { .api }
/**
 * Add variation selector to make emoji render in emoji style
 * @param char - The character
 * @returns Character with VS16 applied
 */
function addEmojiStyle(char: string): string;
```

**Usage Examples:**

```typescript
import { addEmojiStyle } from "@emoji-toolkit/combiner";

// Force emoji style for sun character
const sun = addEmojiStyle("☀");
console.log(sun); // ☀️ (emoji style)

// Force emoji style for heart
const heart = addEmojiStyle("❤");
console.log(heart); // ❤️ (emoji style)

// Apply to multiple characters
const chars = ["☀", "⭐", "☁"];
const emojiStyled = chars.map(addEmojiStyle);
console.log(emojiStyled); // ["☀️", "⭐️", "☁️"]

// Combine with other functions
import { sequence } from "@emoji-toolkit/combiner";
const weather = sequence(["☀", "☁", "⛅"].map(addEmojiStyle), " ");
console.log(weather); // ☀️ ☁️ ⛅️
```

## Background

Some Unicode characters can render in two ways:
1. **Text style**: Appears as a simple text character, often black and white
2. **Emoji style**: Appears as a colorful emoji

The Variation Selector-16 (U+FE0F) forces the emoji style presentation. This is important for cross-platform consistency, as different systems may have different default rendering preferences for certain characters.

### Characters That Benefit from VS16

Common characters that can render in both text and emoji styles:
- ☀ Sun
- ☁ Cloud
- ⭐ Star
- ❤ Heart
- ☂ Umbrella
- ✈ Airplane
- ⚽ Soccer ball
- ☎ Telephone
- ✉ Envelope
