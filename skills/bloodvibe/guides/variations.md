# Variations

A variation is a copy that answers one question: what if this part were different? The original stays as it is, so that the person can compare.

1. **Copy first.** `artboard_duplicate` with a title for each: `{"cardId": "1A", "titles": ["Calm", "Loud", "Photo first"]}`. The copies stand in a row beside the original. Never try things on the original.
2. **Give each copy one direction**, and say it in its title. Change one of these on purpose and leave the rest:
   - **Layout**: another order, another grid, another part in the lead, more or less on the page.
   - **Style**: corners, lines, shadows, pictures or no pictures, quiet or loud.
   - **Colour**: another main colour, dark in place of light, fewer colours.
   - **Type**: another font, a larger step between the sizes, another weight.
3. **Make the difference large enough to see** at a small size. Three copies with other shades of one blue are one variation. Words, prices and facts stay the same, unless the words are the question.
4. **Change a copy as a whole.** A layout is an edit of the file. For a colour or a font use `artboard_patch` with `find`, `to` and the `cardIds` of the copy: `{"find": {"color": "#c0392b"}, "to": "#1f6f5c", "cardIds": ["2A"]}`. Look under `notChanged` in the answer: a stylesheet that the original uses too is not changed. Set the value in the copy itself, in a `<style>` behind the link.
5. **Check each one** as the guide `review` says. A new font needs an answer without `missingFonts`.
6. **Show them together** with the original, and say for each in one sentence what is different and what it is good for. Name the one that you would take.

When the person chooses, go on with that copy. Delete the other cards only when the person says so: `card_delete` takes the card, the file stays.
