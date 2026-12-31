> Source: https://github.com/carbon-design-system/carbon/blob/main/packages/web-components/src/components/card/card.mdx

# Card

[Source code](https://github.com/carbon-design-system/carbon/tree/main/packages/web-components/src/components/card)
&nbsp;|&nbsp;
[Usage guidelines](https://www.carbondesignsystem.com/components/card/usage)
&nbsp;|&nbsp;
[Accessibility](https://www.carbondesignsystem.com/components/card/accessibility)

## Table of Contents

- [Overview](#overview)
- [Clickable](#clickable)
- [Disabled](#disabled)
- [Title heading](#title-heading)
- [Productive and Expressive](#productive-and-expressive)
- [With AI Label](#with-ai-label)
- [With Flush Body](#with-flush-body)
- [With Header Actions](#with-header-actions)
- [With Header Media](#with-header-media)
- [With Horizontal Media](#with-horizontal-media)
- [With Icon](#with-icon)
- [With Media](#with-media)
- [With Title Leading Icon](#with-title-leading-icon)
- [With Title Media](#with-title-media)
- [With Title Trailing Icon](#with-title-trailing-icon)
- [With Truncated Title](#with-truncated-title)
- [With Video](#with-video)
- [Component API](#component-api)
- [CDN](#cdn)
- [Feedback](#feedback)

## Overview

The `cds-card` component is a composable container built from ten custom
elements. The root `cds-card` element owns layout and interactivity while child
elements handle each visual region.

## Clickable

A clickable card makes the entire surface interactive. Set `aria-label` or
`aria-labelledby` on `cds-card` to provide an accessible name; it is applied to
the interactive element inside the card. When `href` is set the card renders as
an `<a>` element; otherwise it uses `role="button"` with full keyboard support
(Enter / Space).

## Disabled

`disabled` mutes the card and exposes its disabled state to assistive
technology. A disabled card that is not `clickable` is exposed as a group with
`aria-disabled="true"`; set `aria-label` or `aria-labelledby` on `cds-card` so
the group has an accessible name. Pass `disabled` separately to interactive
elements inside the card, because the card does not set their native disabled
state.

## Title heading

`cds-card-title` renders the title text in a heading element, so assistive
technology users can navigate cards by heading. The default is `<h2>`, which
assumes the page has an `<h1>`. Set `title-level` (`h1`–`h6`) to continue the
heading hierarchy of the page without skipping a level. The label and
description are not part of the heading, and a title with no text does not
expose an empty heading.

Inside a clickable card without `href`, which has `role="button"`, assistive
technology reads the card by its accessible name and does not list the heading.
A card with `href` is a link, and its heading stays in the heading list.

```html
<cds-card-title title-level="h3">Usage report</cds-card-title>
```

## Productive and Expressive

The `density` attribute controls the heading typography token used inside the
card title.

## With AI Label

Place `cds-ai-label` in the `decorator` slot of `cds-card-header`. The card
automatically adds the `has-ai-label` attribute and applies the AI gradient
border treatment.

## With Flush Body

`is-flush` on `cds-card-body` removes all padding so content sits edge-to-edge.

## With Header Actions

Place `cds-card-actions` in the `actions` slot of `cds-card-header`. The actions
sit end-aligned in the header and the title fills all remaining space, with no
JavaScript measurement. The actions slot is capped at 50% of the header; items
that do not fit collapse into a `cds-overflow-menu`, and selecting a menu item
triggers the original button. Labels for the menu are resolved from the
`cds-card-action` `label`, then the button's `label`, `aria-label`, `title` or
text content.

```html
<cds-card-header>
  <cds-card-title>Title</cds-card-title>
  <cds-card-actions slot="actions">
    <cds-card-action label="Edit">…</cds-card-action>
  </cds-card-actions>
</cds-card-header>
```

## With Header Media

Place an icon, avatar, tag or image in the `header-media` slot of
`cds-card-header`. It renders in a row above the title, sharing that row with
any actions; the title drops to a full-width second row.

```html
<cds-card-header>
  <cds-tag slot="header-media">New</cds-tag>
  <cds-card-title>Title</cds-card-title>
</cds-card-header>
```

## With Horizontal Media

Set `horizontal` on `cds-card`. `cds-card-media` will self-assign to the `media`
slot and the card renders a flex row layout. Use `media-position="end"` to move
media to the right.

## With Icon

Override the default `ArrowRight` icon in the clickable footer via the
`footer-icon` slot. A disabled clickable card always shows the `Error` icon
instead, as in the React card.

## With Media

## With Title Leading Icon

## With Title Media

Place a media element in the `title-media` slot of `cds-card-title` to render it
to the left of the title text block.

```html
<cds-card-title>
  <img slot="title-media" src="…" alt="" />
  Title
</cds-card-title>
```

## With Title Trailing Icon

## With Truncated Title

Use `title-truncate` to clip long titles. A boolean attribute gives single-line
ellipsis; a numeric value sets `-webkit-line-clamp` for multi-line truncation.

## With Video

## Component API

_The full props/attributes table is generated from the component source. See the **Source code** link at the top of this page, or the live API table in [Storybook](https://web-components.carbondesignsystem.com)._

## CDN

## CDN

This component is also available via CDN.

```html
// SPECIFIC VERSION (available starting v2.0.0)
<script type="module" src="https://1.www.s81c.com/common/carbon/web-components/version/v2.70.0/card.min.js"></script>
```

## Feedback

Help us improve this component by submitting
[feedback](https://github.com/carbon-design-system/carbon/issues/new/choose).
