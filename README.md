# BuildCalc

**Construction Materials & Cost Estimation Platform** — a lightweight, browser-based toolkit for preliminary construction quantity and cost planning.

BuildCalc is an open-source learning and planning tool for civil engineering students, builders, contractors and engineers, with a focus on practical workflows and Nigerian naira cost schedules.

## Features — v0.2.0

- Concrete volume and indicative nominal mix material estimator
- Block quantity estimator for simple rectangular walls
- Theoretical reinforcement bar mass estimator
- Editable material cost schedule in Nigerian naira (NGN)
- Project name, client and location fields
- Contingency allowance and live estimate totals
- Save, load and delete up to 30 estimates in the current browser
- Export cost schedules to CSV
- Print cost estimates or save as PDF using the browser print dialog
- Responsive layout for mobile and desktop
- No account, server or build tools required

## Run locally

Download or clone the repository, then open `index.html` in a modern web browser. The app uses plain HTML, CSS and JavaScript and has no external runtime dependencies.

## Publish with GitHub Pages

1. Open the repository **Settings**.
2. Choose **Pages** in the sidebar.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. Wait for GitHub Pages to publish the site. The public URL will appear in Pages settings.

## Calculation assumptions and limitations

- **Concrete:** geometric wet volume is multiplied by a configurable wastage allowance. Indicative dry material volume uses a 1.54 factor and user-selected nominal volume proportions. Cement bag volume is approximated as 0.0347 m³ per 50 kg bag. This is not a designed concrete mix.
- **Blocks:** assumes nominal 450 mm or 400 mm length, 225 mm height, and 10 mm mortar joints. Wall openings are deducted by their total area. The result is a preliminary face-area estimate.
- **Reinforcement:** theoretical unit mass uses the common approximation `d²/162 kg/m`, where diameter `d` is in millimetres. No bar bending schedule, laps, hooks or cutting lengths are generated.
- **Cost schedule:** all rates and quantities are user-entered; no live market prices are supplied.
- **Saved estimates:** stored in browser local storage on the device and browser where they were created. They are not synced to an account or backed up automatically.

**Important:** Outputs are preliminary estimates, not structural design or construction instructions. Verify dimensions, material specifications, local rates, applicable codes and all quantities against project drawings and with a qualified professional before procurement or construction. The user is responsible for checking assumptions and inputs.

## Contributing

Issues and pull requests are welcome. Please include clear reproduction steps for bugs and explain the engineering assumptions behind proposed calculation changes. Tests and references to applicable standards are encouraged.

## License

MIT — see [LICENSE](LICENSE).
