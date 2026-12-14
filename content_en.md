layout: true
  
<div class="my-header"></div>

<div class="my-footer">
  <table>
    <tr>
      <td style="text-align:right">Sächsische Landesbibliothek – Staats- und Universitätsbibliothek</td>
      <td>14th December 2026</td>
      <td style="text-align:right"><a href="https://www.slub-dresden.de/">www.slub-dresden.de</a></td>
    </tr>
    <tr>
      <td style="text-align:right">Referat 4.3</td>
      <td />
    </tr>
  </table>
</div>

<div class="my-title-footer">
  <table>
    <tr>
      <td style="text-align:left"><b>Kay-Michael Würzner</b></td>
    </tr>
    <tr>
      <td style="text-align:left">Referat 4.3</td>
    </tr>
    <tr>
      <td style="font-size:8pt"><b>14th December 26</b></td>
    </tr>
    <tr>
      <td style="font-size:8pt">LaTeX Module: Scientific Posters</td>
    </tr>
  </table>
</div>

---

class: title-slide
count: false

# Creating Scientific Posters with LaTeX

---

# Overview

1. Scientific posters: Design & LaTeX ecosystem
2. Document classes & alternatives (`tikzposter`, `beamerposter`, `baposter`)
3. Core elements of `tikzposter`
4. Customizing layout, colors, and blocks
5. Hands-on practice in Overleaf (via `tex.zih.tu-dresden.de`)

---

class: part-slide
count: false

# Scientific Posters & LaTeX Ecosystem

---

# Why LaTeX for Scientific Posters?

- **Consistent typography** across large paper formats (`A0`, `A1`)
- **Vector graphics & math** scale without quality loss
- **Reproducibility & version control** (Git, Overleaf)
- **Separation of content and style** via themes and custom block definitions

### Key Design Rules (Quick Reminder)
- Less text, more visual structure (columns, blocks, whitespace)
- Readable from 1.5–2 m distance ($\ge 24\text{pt}$ body font)
- Clear visual hierarchy and scannable takeaways

---

# Choosing a Document Class

| Class | Underlying Engine | Strengths | Best For |
| :--- | :--- | :--- | :--- |
| **`tikzposter`** | TikZ / PGF | Modern themes, easy custom styles, flexible blocks | Modern conference posters (our focus today) |
| **`beamerposter`** | `beamer` | Reuses presentation themes and syntax | Users familiar with `beamer` slides |
| **`baposter`** | TikZ / PGF | Structured multi-column grid boxes | Classic box-grid layouts |
| **`sciposter`** | Standard LaTeX | Lightweight, simple setup | Minimalist, traditional posters |

---

class: part-slide
count: false

# Core Elements of `tikzposter`

---

# Minimal Working Example

```latex
\documentclass[25pt, a0paper, portrait]{tikzposter}

\title{Scientific Poster Title}
\author{Jane Doe, John Smith}
\institute{SLUB Dresden / TU Dresden}

\begin{document}
\maketitle

\block{Introduction}{
  Your introductory text goes here.
}

\end{document}
```

- Class options control **base font size** (`12pt`–`25pt`), **paper size** (`a0paper`, `a1paper`, `a2paper`), and **orientation** (`portrait`, `landscape`).

---

# Structuring Content: Block Elements

- **`\block{Title}{Content}`**: Primary content container (leave `{Title}` empty for borderless/headerless boxes)
- **`\innerblock{Title}{Content}`**: Nested sub-sections inside a block
- **`\note{Content}`**: Sticky-note style callouts attached to a block

```latex
\block{Results}{
  Main findings and overview text.
  
  \innerblock{Key Takeaway}{
    Highlighted sub-section inside the main block.
  }
}
\note[targetoffsetx=2cm, targetoffsety=-1cm]{Additional annotation}
```

---

# Structuring Content: Columns & Subcolumns

- columns environment: Divides the poster canvas into vertical columns
- **`\column{Width}`**: Sets the column width relative to \textwidth (e.g., 0.4 + 0.6 = 1.0)
- **subcolumns / `\subcolumn{Width}`**: Splits an existing column into nested sub-columns

```latex
\begin{columns}
  \column{0.4}
    \block{Methods}{...}
  \column{0.6}
    \block{Discussion}{...}
    \begin{subcolumns}
      \subcolumn{0.5} \block{Part A}{...}
      \subcolumn{0.5} \block{Part B}{...}
    \end{subcolumns}
\end{columns}
```

---

# Theming & Color Palettes

`tikzposter` ships with built-in themes and color schemes:

```latex
\usetheme{Default} % Alternatives: Rays, Basic, Simple ...
\usecolorstyle[colorPalette=BlueGrayOrange]{Denmark}
```

### Custom Corporate Design Colors
Override colors directly using `xcolor`:

```latex
\definecolor{myPrimary}{HTML}{F68712}
\definecolor{myText}{HTML}{545454}

\colorlet{backgroundcolor}{white}
\colorlet{blocktitlefgcolor}{myPrimary}
\colorlet{blockframecolor}{myPrimary}
\colorlet{blockbodyfgcolor}{myText}
```

---

# Layout Themes

- **Task:** Bundles a complete visual preset—combining a color style, background, title style, block style, innerblock style, and note style in a single command.
- **Predefined Options:** `Default`, `Rays`, `Basic`, `Simple`, `Envelope`, `Wave`, `Board`, `Autumn`, `Desert`
- **Selection & Custom Overrides:** Load a theme first, then override individual components afterwards:

```latex
\usetheme{Simple} % Sets Denmark colors + Minimal block style

% Override individual parts of the loaded theme:
\useblockstyle{Default}
\usebackgroundstyle{VerticalGradation}
```

---

# Color Styles (`\usecolorstyle`)

* **Task:** Maps the three abstract palette colors (`colorOne`, `colorTwo`, `colorThree`) to semantic poster roles (`backgroundcolor`, `blocktitlebgcolor`, `blockframecolor`, `notebgcolor`, etc.).
* **Predefined Options:** `Default`, `Australia`, `Britain`, `Sweden`, `Spain`, `Russia`, `Denmark`, `Germany`
* **Selection & Custom Overrides:**

```latex
\usecolorstyle{Denmark} % Maps abstract swatches to specific UI elements

% Fine-tune individual semantic color roles with xcolor:
\definecolor{slubOrange}{HTML}{F68712}
\colorlet{blocktitlefgcolor}{slubOrange}
\colorlet{blockframecolor}{slubOrange}

```

---

# Color Palettes (`colorPalette`)

* **Task:** Defines the actual color values (swatches) stored in `colorOne`, `colorTwo`, and `colorThree`—decoupled from where they are used.
* **Predefined Options (5):** `Default`, `BlueGrayOrange`, `GreenGrayViolet`, `PurpleGrayBlue`, `BrownBlueOrange`
* **Selection & Custom Definition:**

```latex
% Combine any palette with any color style:
\usecolorstyle[colorPalette=BlueGrayOrange]{Denmark}

% Or define your own reusable palette:
\definecolorpalette{SLUBPalette}{
  \definecolor{colorOne}{HTML}{F68712}
  \definecolor{colorTwo}{HTML}{545454}
  \definecolor{colorThree}{HTML}{E5E5E5}
}
\usecolorstyle[colorPalette=SLUBPalette]{Denmark}

```

---

class: part-slide
count: false

# Hands-On Practice in Overleaf

---

# Your Task (Overleaf / TU Dresden)

1. Open Overleaf via **`tex.zih.tu-dresden.de`** (no registration required for the workshop).
2. Create a new blank project and paste the provided template (`main.tex`).
3. **Customize the poster:**
   - Change the paper format to `landscape` or adjust column widths (`\column{...}`).
   - Define your own institutional color (`\definecolor`) and apply it to `blockframecolor`.
   - Add a second column with an `\innerblock` and a QR code linking to your project or ORCID.
   - Experiment with `\defineblockstyle` to alter rounded corners or line widths.

---

class: part-slide

# Thank you for your attention!

<center>
Questions & Live Troubleshooting in Overleaf
</center>
