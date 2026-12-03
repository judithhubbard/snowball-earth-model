// Text for the Snowball Earth Model page (index.html).
// Edit freely, then commit; the page reads this file each time it loads.
//
// Format:
//   === name ===     starts a section; do not rename or delete these lines.
//   blank line       new paragraph
//   ## Heading       heading
//   - item           bullet point (in a list section, each "- " line is one item)
//   **bold**  *italic*
//   $x_i$            inline math (LaTeX);  \[ ... \]  on its own line = displayed equation
//   Lines starting with // are notes like this one and are not shown.
//
// Numbers in the scenarios, slider-notes, ice-rules and equations sections describe the code.
// Changing them here does not change the model.

=== intro ===
Geological records suggest that the Earth was completely or almost completely glaciated at least three times, all in the Proterozoic:

- Makganyene glaciation, ~2.4 Ga (one of the Paleoproterozoic Huronian glaciations, ~2.45–2.2 Ga)
- Sturtian glaciation, ~717–661 Ma
- Marinoan glaciation, ~650–635 Ma

Since then, ice has never again reached the tropics.

What controls glaciation, and how can the Earth ice over? Explore the feedbacks yourself here. This model takes into account how the Sun's energy is absorbed or reflected by land and ocean at different latitudes. It includes an ice–albedo feedback (more ice → more energy reflected → Earth cools). Carbon dioxide affects greenhouse warming; it arrives from volcanic activity and is removed by silicate weathering, especially under warm and wet conditions. Change the Sun, CO₂, volcanic rate or continents and watch the ice line respond and evolve over time. Drag on the map to redraw coastlines.

=== scenarios ===
- **Modern Earth** — Sun 100% · CO₂ 420 ppm · volcanism 1× · basalt 0% · modern continents
- **Neoproterozoic** — Sun 94% · CO₂ 420 ppm · volcanism 0.5× · basalt 7% · low-latitude supercontinent

=== slider-notes ===
- CO₂ slider: override; the carbon cycle continues from there
- Volcanism: CO₂ input, × today
- Fresh basalt: weathers 8× faster than average crust. Known provinces: Franklin 1.5% of land, Siberian Traps 5%, CAMP 7%
- Balance for modern Earth: 280 ppm

=== ice-rules ===
- Sea ice where annual mean T < −1 °C
- Land ice where annual mean T < −8 °C
- Albedo: ocean 0.28 · land 0.35 · ice 0.65

=== caption-globe ===
Modern continents are drawn from a coarse 10° map. For other layouts, the land in each band is drawn as one continent; only the fraction of each band that is land matters to the model.

=== caption-temperature ===
Annual-mean temperature by latitude. Dashed lines: land and sea ice thresholds.

=== caption-phase ===
Global mean temperature against atmospheric CO₂. The trail is the path taken; the dot is now.

=== caption-map ===
Coastline editor. Bands drawn with height proportional to area; land on the left, ocean on the right. Drag to move a coastline.

=== caption-timeseries ===
Global mean temperature (black, left axis); CO₂ in the air (blue, solid) and dissolved in the ocean in atmospheric-ppm equivalent (blue, dashed), right axis, log scale.

=== equations ===
## Model equations

Ninety latitude bands, 2° each. For band $i$ with $x_i = \sin\varphi_i$ at its midpoint, land fraction $f_i$, and temperature $T_i$:

\[ C_i \frac{dT_i}{dt} = Q\,s(x_i)\,(1-\alpha_i) \;-\; \big(A - \Delta F + B\,T_i\big) \;-\; C_{\rm tr}\,(T_i - \bar T) \]

Sunlight by latitude: $s(x) = 1 - 0.241\,(3x^2 - 1)$, with $Q = 340$ W m⁻² × (solar constant / 100%).

Albedo from surface type and ice cover, where $\ell_i$ and $o_i$ are the ice-covered fractions of the land and ocean in the band (0 above the threshold + 3 °C, 1 below the threshold − 3 °C, linear between; thresholds −1 °C for sea ice, −8 °C for land ice):

\[ \alpha_i = f_i\big[(1-\ell_i)\,0.35 + \ell_i\,0.65\big] + (1-f_i)\big[(1-o_i)\,0.28 + o_i\,0.65\big] \]

Thermal emission $A + B T$ with $A = 196$ W m⁻², $B = 2.1$ W m⁻² °C⁻¹ at 420 ppm CO₂. Extra greenhouse forcing from CO₂ at concentration $c$:

\[ \Delta F = 5.35\,\ln\frac{c}{420} + 0.39\left[\ln\frac{c}{420}\right]^2 \quad\text{(second term only for } c > 420\text{)} \]

Heat transport toward the global mean with $C_{\rm tr} = 2.7$ W m⁻² °C⁻¹. Heat capacity $C_i = 0.5 f_i + 8\,(1-f_i)$ W yr m⁻² °C⁻¹ (ocean responds slowly, land quickly).

Carbon cycle, when on. Volcanic input $V = 0.044$ ppm yr⁻¹ × the volcanic multiplier. Weathering on ice-free land, faster where warm and at higher CO₂:

\[ W = k\,(1 + 7b)\,V_0 \left(\frac{c}{420}\right)^{0.3} \sum_i w_i\, f_i\,(1-\ell_i)\, e^{(T_i - 15)/13.7} \]

where $w_i$ is the band's fraction of Earth's surface, $b$ is the fraction of land that is fresh basalt (weathering 8× average crust), and $k$ is fixed so that $W = V$ for the modern Earth at the pre-industrial 280 ppm.

Half of the volcanic CO₂ is released under the sea. The ocean holds dissolved CO₂ in an amount $O$ (in atmospheric-ppm equivalent) that, over open water, equilibrates with the air in ~1000 years toward $O = 0.5\,c$. Under sea ice, exchange is cut to the open-water fraction plus 10% of the ice-covered area (cracks and thin ice), so submarine CO₂ accumulates in the ocean and is released when the ice breaks up:

\[ \frac{dc}{dt} = 0.5\,V - W + E, \qquad \frac{dO}{dt} = 0.5\,V - E, \qquad E = \frac{O - 0.5\,c}{1.5}\,\frac{\text{contact}}{1000\ \text{yr}} \]

## What the Neoproterozoic scenario assumes, and why

- Sun 94%: its luminosity at 700 Ma from standard solar evolution.
- Low-latitude supercontinent: Rodinia straddled the equator.
- Fresh basalt 7% of land: the Franklin large igneous province erupted across equatorial Laurentia at 717 Ma, the age of the Sturtian onset (~1.5% of land), with several other Cryogenian provinces; 7% is the size of the largest known province (CAMP). Basalt consumes CO₂ ~8× faster than average crust per unit area (Dessert et al. 2003).
- Volcanism 0.5×: Neoproterozoic outgassing is not measured. Continental-arc activity, traced by detrital zircons, was at a minimum through the Cryogenian (McKenzie et al. 2016, *Science*), which argues for reduced CO₂ output; half of modern is within the range considered.

With these values CO₂ falls below this model's freezing point of ~190 ppm (with a 94% Sun). Comprehensive climate models freeze at ~100–300 ppm under the same Sun. Ice thresholds are set from present-day observations: sea-ice edges sit at annual mean air temperatures of about −1 to −5 °C, ice-sheet margins near −8 °C; the model uses −1 °C for sea ice, at the warm end of that range, and consequently has somewhat more sea ice than today (edge at ~58° rather than ~62°). One planetary albedo, 0.65, is used for all ice. The exit from the frozen state occurs at ~0.25 bar of CO₂; published estimates range from 0.1 to over 0.3 bar depending on ice albedo and dust. Under full ice cover the model's weathering is zero: there is no exposed rock and, on a frozen planet, almost no rain. Half of volcanic CO₂ enters the ocean rather than the air. With 10% of the ice-covered ocean still exchanging gas through cracks and thin ice, the ocean stays close to equilibrium with the air and simply holds a third of the added carbon, which makes the frozen interval about 1.5× longer than if all volcanic CO₂ went to the air (~16 Myr in the scenario). A perfectly sealed ocean would store the submarine half entirely, doubling the interval and releasing the stored CO₂ when the ice breaks; how leaky the ice was is not known.

Two simplifications affect timing and sensitivity. The ocean here holds half as much CO₂ as the air; the real ocean holds ~50× more carbon, so this model's carbon cycle responds in ~10 kyr rather than hundreds of kyr. With $B = 2.1$ the model warms ~1.9 °C per doubling of CO₂, below the IPCC likely range of 2.5–4 °C.
