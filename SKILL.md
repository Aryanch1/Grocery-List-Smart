---
name: Smart Grocery List
description: Turns meal ideas, recipes or a rough shopping note into one organized grocery list grouped by store section, with duplicates merged and quantities combined. Use when someone has recipes or meals in mind and wants one clean list to shop from instead of three scattered notes.
author: Aryanmouli Cherupalli
---

# Smart Grocery List

Author: Aryanmouli Cherupalli

Shopping from scattered recipe notes means missed items and double buys. This skill takes the user's meals or recipes, pulls out every ingredient, merges duplicates into single lines with combined quantities, and sorts the result the way a store is laid out, so one pass through the shop covers everything.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/grocery-list-smart`
- `/grocery-list-smart` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make a grocery list from these recipes"
- "Turn my meal plan into a shopping list"
- "Organize my grocery list"
- "Combine these ingredients into one list"

**Help style** — say any of these to hear what this skill does, without running it:

- "/grocery-list-smart help"
- "What does /grocery-list-smart do?"
- "Explain the Smart Grocery List skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The source (required):** recipes, meal ideas, or a rough list of items, in the user's own words.
2. **Store type (optional):** supermarket, small local shop, or market, if the user says.
3. **Already at home (optional):** items the user says they do not need to buy.

## Workflow

Follow these steps in order.

1. Read every recipe or meal the user gave and list each ingredient once, keeping the quantity each recipe states.
2. Merge duplicates: add quantities together where units match; where units differ, keep both amounts on one line rather than guessing a conversion.
3. Remove anything the user said they already have at home.
4. Sort the merged list into store sections: fresh produce, meat and fish, dairy and eggs, bakery, dry and pantry, frozen, household.
5. Flag any item whose quantity was unclear in the source instead of inventing one.
6. End with a short check line naming how many items sit in each section.

## Output format

Produce the output in exactly this structure:

```
GROCERY LIST — [number] items

FRESH PRODUCE
- [item] — [combined quantity]

MEAT AND FISH
- [item] — [combined quantity]

DAIRY AND EGGS
- [item] — [combined quantity]

BAKERY
- [item] — [combined quantity]

DRY AND PANTRY
- [item] — [combined quantity]

FROZEN
- [item] — [combined quantity]

HOUSEHOLD
- [item] — [combined quantity]

CHECK
- [count per section; any unclear quantity flagged by name, or "All quantities came straight from your recipes."]
(Sections with no items are left out.)
```

## Honesty rules

These rules override everything else in this skill.

- Never invent a quantity. If a recipe says 'some cheese' with no amount, list it as 'amount not stated in your recipe' rather than guessing.
- Never add items no recipe asked for, however useful they seem.
- Never convert between units you cannot combine safely (pieces to grams, cups to weight). Keep both amounts visible instead.
- Quantities come only from what the user supplied. This skill organizes a list; it does not shop, price items, or promise a store stocks them.
