![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Window Verdict

**Live:** https://thebullbrew.github.io/window-verdict/
**Repo:** https://github.com/thebullbrew/window-verdict

## What it does
Prices a window-replacement quote against the two cheaper roads nobody at the kitchen table mentions: repair & seal every window, or replace only the failed/fogged units and seal the rest. Three roads, one honest NPV over your hold, with seals — REPLACE IT / REPAIR & SEAL / REPLACE THE FAILED ONLY / CLOSE CALL / SALES PITCH.

## The method
Real heat-loss physics, not sales math: annual window heat cost = U-factor × glass area (15 sq ft/window) × heating degree-days × 24, converted to fuel dollars at real heat content and efficiency (gas 100k BTU/therm at 85%, oil 138,500 BTU/gal at 82%, propane 91,500 at 85%, electric 3,412 BTU/kWh, heat pump COP 2.6). Fuel escalates 3%/yr and everything is discounted. Repair & seal is credited a 12% infiltration cut. Replace-all gets its resale recovery at sale and your own comfort value — and still has to win. Includes a break-even quote solver (the most replace-all can cost and still tie the best road) and a −40% to +60% fuel-price sensitivity table.

## Run it
Open `docs/index.html` in any browser, or serve `docs/` from any static host. Everything is client-side; saved cases live in localStorage.
