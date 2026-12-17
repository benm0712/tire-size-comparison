# Tire Size Comparison Tool

Compare two tire sizes side by side — overall diameter, sidewall height, width, circumference, revolutions per mile/km, ground-clearance change, and speedometer error.

## Use it

Open `index.html` in any browser, or use the GitHub Pages link for this repository.

Enter tire sizes in the standard format, for example `205/55R16` and `225/45R17`. Results update as you type.

## How it calculates

- Sidewall height = width × aspect ratio ÷ 100
- Overall diameter = (rim diameter × 25.4) + 2 × sidewall height
- Circumference = π × overall diameter
- Actual speed = indicated speed × new diameter ÷ current diameter

Always check clearance, load rating, and speed rating before changing tire size.
