# Formatting

Format text content with emoji elements for enhanced presentation and visual appeal.

## Capabilities

### Bullet List

Create emoji-based bullet lists by prefixing each text item with an emoji. Items are joined with newline characters for proper list formatting.

```typescript { .api }
/**
 * Create emoji bullet points
 * @param emoji - Bullet emoji
 * @param items - Array of text items
 * @returns Formatted bullet list with newline separators
 */
function bulletList(emoji: string, items: string[]): string;
```

**Usage Examples:**

```typescript
import { bulletList } from "@emoji-toolkit/combiner";

// Task list with checkmarks
const tasks = bulletList("✅", [
  "Complete documentation",
  "Write tests",
  "Deploy to production"
]);
console.log(tasks);
// ✅ Complete documentation
// ✅ Write tests
// ✅ Deploy to production

// Feature list with stars
const features = bulletList("⭐", [
  "Fast performance",
  "Easy to use",
  "Well documented"
]);
console.log(features);
// ⭐ Fast performance
// ⭐ Easy to use
// ⭐ Well documented

// Warning list
const warnings = bulletList("⚠️", [
  "This action cannot be undone",
  "Backup your data first",
  "Review all changes carefully"
]);
console.log(warnings);
// ⚠️ This action cannot be undone
// ⚠️ Backup your data first
// ⚠️ Review all changes carefully

// Menu items
const menu = bulletList("🍽️", [
  "Pizza Margherita - $12",
  "Caesar Salad - $8",
  "Tiramisu - $6"
]);
console.log(menu);
// 🍽️ Pizza Margherita - $12
// 🍽️ Caesar Salad - $8
// 🍽️ Tiramisu - $6

// Progress indicators
const steps = bulletList("➡️", [
  "Step 1: Initialize project",
  "Step 2: Configure settings",
  "Step 3: Deploy application"
]);
console.log(steps);
// ➡️ Step 1: Initialize project
// ➡️ Step 2: Configure settings
// ➡️ Step 3: Deploy application

// Empty list
const empty = bulletList("📌", []);
console.log(empty); // ""

// Single item
const single = bulletList("🔔", ["New notification"]);
console.log(single); // 🔔 New notification
```

## Common Bullet Emojis

Suggested emojis for different list types:

**Task Lists:**
- ✅ Completed tasks
- ⬜ Pending tasks
- ❌ Failed/cancelled tasks
- 🔄 In-progress tasks

**Informational Lists:**
- 📌 Important points
- 💡 Ideas/tips
- ℹ️ Information
- 📝 Notes

**Priority Lists:**
- 🔴 High priority
- 🟡 Medium priority
- 🟢 Low priority
- ⭐ Featured items

**Category Lists:**
- 🎯 Goals
- 🎨 Design items
- 💻 Technical items
- 📊 Analytics/metrics

**Interactive Lists:**
- 👉 Action items
- ➡️ Sequential steps
- 🔗 Links
- 📎 Attachments
