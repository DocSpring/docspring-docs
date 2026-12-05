---
title: Right-to-left Languages
description: Support for right-to-left languages like Arabic and Hebrew in DocSpring
sidebar:
  order: 11
---

DocSpring supports right-to-left languages such as Arabic and Hebrew.

## String Order

When submitting data that contains Hebrew, Arabic, or other right-to-left text, please provide the strings in **logical order**. DocSpring will automatically detect and convert the text to **visual order** (right-to-left) when rendering it on the PDF, and embeds a font that has the field's characters.

### What is Logical Order?

**Logical order** is the sequence in which characters are stored in memory and typed on a keyboard. This is the standard way text is handled in modern software systems, following the Unicode standard. When you type Hebrew or Arabic text, even though it appears right-to-left on your screen, the characters are stored in the order they were typed.

**Visual order**, on the other hand, is how the text appears when displayed. For RTL languages, this means the text is rendered right-to-left.

### Field Alignment

When setting up a PDF template that uses a right-to-left language, you should change the default text field alignment from left to right. This will ensure that your text is right-aligned in your fields. You can change this by visiting your Template Settings, then scroll down to the "Text Defaults" section on the right. This default text alignment setting can be overridden for each field, so your template can also include some fields that use a left-to-right language.

### Example

When sending Hebrew or Arabic text to DocSpring's API, submit it in the same character sequence as stored in your source files or database. This is the standard Unicode representation.

```json
{
  "data": {
    "hebrew_greeting": "שלום עולם",
    "mixed_text": "Hello שלום 123",
    "arabic_text": "مرحبا بالعالم"
  }
}
```

The text should be encoded in UTF-8 and sent in logical order (the order in which characters are stored in memory). DocSpring will automatically apply the Unicode Bidirectional Algorithm to render the text correctly as right-to-left on the PDF.

### Mixed Latin and Right-to-Left Text

DocSpring orders mixed text with the [Unicode Bidirectional Algorithm (UAX #9)](https://www.unicode.org/reports/tr9/). Inside a Hebrew or Arabic sentence, a Latin phrase with digits or punctuation (like "S&P 500" or "DocSpring 2026") can be split up and reordered.

To keep a phrase in order, wrap it in a Left-to-Right Isolate (`LRI`, `U+2066`) and a Pop Directional Isolate (`PDI`, `U+2069`): `"\u2066S&P 500\u2069"`.

:::note
DocSpring removes these directional characters (`U+2066` to `U+2069`, `U+202A` to `U+202E`, `U+200E`, `U+200F`) after ordering the text, since they can show as boxes in some PDF viewers.
:::

:::caution
An earlier version of this page suggested sending text reversed ("500 P&S" to print "S&P 500"). Please don't: it relied on a bug in how DocSpring ordered digits after Latin words, and reversed text prints reversed once that's fixed. Send the text as you would type it, with the Latin phrase wrapped in isolates as shown above, which prints in order either way.
:::

---

## Example

Here is a screenshot of an example generated PDF that includes both Hebrew and English text:

![Hebrew and English text example](@images/hebrew-and-english.png)

_Please contact [support@docspring.com](mailto:support@docspring.com) if you need a different font._
