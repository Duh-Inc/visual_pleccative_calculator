# Visual pleccative calculator

A calculator for **pleccative numbers**: three number lines (positive `+`, pleccative `|`, omegative `ω`) set 120° apart on a hex grid, where adding means adding vectors and multiplying means rotating and stretching.

Open `index.html` in a browser. No build step, no dependencies.

Inspired by [this YouTube Short](https://www.youtube.com/shorts/RP6hlKQOuzw).

## Rules

- `+1 + |1 + ω1 = 0` (the three unit vectors cancel)
- Negatives point backwards along an axis, so `−|1` is the hex between `+1` and `ω1`
- `|×| = ω`, `ω×ω = |`, `|×ω = +1`

## Features

- Expression input with brackets, `+ − × ÷`, powers, `mod` (Euclidean remainder) and `conj`
- Exact arithmetic with fractions (division always works; results off the grid are marked)
- Hex plane that draws the last operation: tip-to-tail vectors for sums, a rotation arc for products
- Switch between pleccative notation and Eisenstein notation (`a + bω`, with `ω = e^(2πi/3)`)
- Results in a signed shortest form (one positive and one negative term) or the original video's form
- Keyboard: digits, `+ - * / ^ ( )`, `l`/`p` for `|`, `w` for `ω`, `%` for mod, Enter, Backspace, Esc, Ctrl+Z

## Why it works

The omegative unit is the cube root of unity `ω = e^(2πi/3)` and the pleccative unit is `ω²`. Since `1 + ω + ω² = 0`, pleccative numbers are exactly the Eisenstein integers `ℤ[ω]`.
