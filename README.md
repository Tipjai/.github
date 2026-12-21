<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tipjai/.github/main/profile/tipjai-dark.png">
  <img src="https://raw.githubusercontent.com/Tipjai/.github/main/profile/tipjai-light.png" width="144" alt="Tipjai">
</picture>

# Tipjai on GitHub

This repository holds the [public profile](profile/README.md) and the [default pull request template](PULL_REQUEST_TEMPLATE.md).

<img src="https://raw.githubusercontent.com/Tipjai/.github/main/profile/on-air.svg" width="100%" alt="A message travels through a microphone to a live stream.">

[Visit Tipjai](https://tipjai.com/) / [Developer guide](https://docs.tipjai.com/en/developers/api) / [See recent changes](https://github.com/Tipjai/.github/commits/main/)

When changing the profile, preview the artwork in light and dark modes. Use public demos and public URLs. Keep invitations, project access, private links and unpublished work out of this repository.

## Refresh the voice comparison

The [chart](profile/voice-results.svg) is a snapshot of the [14 October 2026 study](https://research.tipjai.com/en/research/thai-tip-alert-benchmark/#results). It uses the percentages displayed in [Voice Lab](https://research.tipjai.com/en/voice-lab/#listen). The profile makes no requests to the research site until someone follows a link.

1. Check that the study and the listening board still describe the same test. If the test changes, update the source, date, sample size and interval together.
2. Read the board in rank order. Each SVG line starts at zero. Set `y2` to the displayed percentage without the percent sign. Set both x coordinates to `32 + 16 × (rank − 1)`. Update the line title and highlight only Tipjai Voice 1.
3. Check the scale, pointer, labels and alt text against the board. The current layout fits 33 voices and rates up to 35%. Adjust the layout before adding more voices or larger rates.

To compare all 33 bars with the published results, run this from the repository root with Node.js 22 or later.

```sh
node --input-type=module <<'JS'
import assert from 'node:assert/strict'
import { readFileSync } from 'node:fs'
const response = await fetch('https://research.tipjai.com/en/voice-lab/')
assert(response.ok)
const rows = [...(await response.text()).matchAll(/aria-label="Hear ([^"]+?): heard wrong ([\d.]+)%/g)]
assert.equal(rows.length, 33)
const svg = readFileSync('profile/voice-results.svg', 'utf8')
const bars = [...svg.matchAll(/<line x1="(\d+)" x2="(\d+)" y2="([\d.]+)"(.*?)><title>([^<]+)<\/title>/g)]
assert.equal(bars.length, rows.length)
rows.forEach(([, name, rate], i) => {
  const x = String(32 + 16 * i)
  const highlight = name === 'Tipjai Voice 1' ? ' class="tipjai"' : ''
  assert.deepEqual(bars[i].slice(1), [x, x, rate, highlight, `${i + 1}. ${name}, ${rate}%`])
})
console.log('All 33 bars match Voice Lab.')
JS
```
