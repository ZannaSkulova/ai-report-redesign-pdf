![AI Report Redesign: from generic to editorial quality](docs/header.png)

# AI Report Redesign | Python & PDF

**From a generic AI-generated PDF to a branded, editorial-quality report page, built with Python and fpdf2.**

A typical AI-generated report uses default fonts, an arbitrary layout and no visual identity. This project rebuilds such a page with a custom corporate design system: structured typography, a balanced two-column layout and consistent branding.

The demo brand is GreenGrid, a fictional company. I invented the company and designed its logo and visual identity specifically for this project, to show how a brand style can be implemented in an AI-generated product. The chart shows sample data.

## Before and after

Full pages: [before (PDF)](docs/layout_before.pdf) · [after (PDF)](docs/layout_after.pdf)

![Report page before and after the redesign](docs/pages.png)

## The chart

![Chart before and after the redesign](docs/charts.png)

## The starting point

The baseline version is a single column set in Helvetica, with a small chart in acid default colors, minimal spacing and a basic hierarchy. There is no header, footer or brand identity.

## What changed

| Area | Before | After |
|---|---|---|
| Layout | Single column | Two balanced columns |
| Typography | Helvetica, basic hierarchy | Inter typeface in several weights |
| Color | Acid chart colors | Corporate palette #457B9D / #B1D2DA |
| Chart | Small, detached from the page | Full content width, integrated |
| Brand | No identity | GreenGrid header and footer |

## The redesigned page

A single A4 page, read from top to bottom:

| Element | Content | Styling |
|---|---|---|
| Header | GreenGrid logo and a row of color dots | Full-width brand band |
| Title | Page headline | Inter Black, up to 32 pt, accent blue |
| Lead | Short summary of the page | Inter Light, 14 pt |
| Chart | Renewable energy capacity, 2015 and 2024 | Full content width, two shades of blue |
| Caption | Figure description | Inter Italic, 10 pt |
| Body | Three sections: visual hierarchy, editorial structure, data presentation | Two columns, 9 pt, justified, 11 pt subheadings |
| Footer | Slogan and the fictional company address | Full-width brand band |

## How it works

- Colors, type sizes, margins and columns are defined once, in `python/style.py`.
- The `StyledPDF` class draws the header and footer and provides title, lead, caption and column functions.
- The page grid uses 20 mm side margins and an 8 mm gap between the two columns.
- Both columns start on the same line of a baseline grid, and body lines are justified word by word.
- The title size is fitted to the content width automatically.
- Body text is split between two columns line by line, without leaving a subheading stranded at the bottom of a column.
- A 10 mm print-safe margin is kept for the header and footer layout.

## My role

- Created the fictional company GreenGrid
- Designed its logo and visual identity
- Modified and extended the AI-generated starting code to apply that identity in Python

## Files

| File | What it does |
|---|---|
| `python/MP_before_full.py` | Baseline AI-generated version |
| `python/MP_after_full.py` | Builds the redesigned page, `layout_after.pdf` |
| `python/style.py` | Style module: constants, colors, fonts and layout functions |
| `images/` | Chart images used by the scripts |
| `docs/` | README images and PDF previews |
| `requirements.txt` | Python dependencies |

## Running it

```
pip install -r requirements.txt
cd python
python MP_before_full.py
```

The redesigned version also needs the Inter font files and the `header.png` and `footer.png` brand assets, which are not included in this repository.

## Tools

Python 3 · fpdf2 · Matplotlib · Adobe Illustrator (brand assets) · Inter typeface
