// Text for the Snowball Earth Model page (index.html).
// Edit freely, then commit; the page reads this file each time it loads.
//
// Format:
//   === name ===     starts a section; do not rename or delete these lines.
//   blank line       new paragraph
//   ## Heading       heading
//   ### Heading      subheading
//   - item           bullet point (in a list section, each "- " line is one item)
//   **bold**  *italic*   [link text](https://...)   [word](tip:name) = word with the tip called name
//   $x_i$            inline math (LaTeX);  \[ ... \]  on its own line = displayed equation
//   Lines starting with // are notes like this one and are not shown.
//   tips section: one line per tip, "name: text". The name links it to a word on the page; keep names as they are.
//
// Numbers in the scenarios and equations sections and in the tips describe the code.
// Changing them here does not change the model.

=== intro ===
Geological records suggest that the Earth was completely or almost completely glaciated at least three times, all in the Proterozoic. Since then, ice has never again reached the tropics. What controls glaciation, and how can the Earth ice over?

This model calculates how much sunlight land, ocean, and ice absorb or reflect at each latitude. It includes two feedbacks:

- **Ice–albedo (positive):** more ice → more sunlight reflected → cooler → more ice.
- **Carbon cycle (negative):** volcanoes add CO₂, which strengthens the greenhouse effect; silicate weathering removes it, faster when warm.

Change the Sun, CO₂, volcanic rate, or continents and watch the ice line respond over time.

Could Earth ice over again today? The Sun is about 6% brighter now than it was 700 million years ago. Try it for yourself.

=== glaciations ===
## Proterozoic global glaciations

- **Makganyene**, ~2.4 Ga (one of the Paleoproterozoic Huronian glaciations, ~2.45–2.2 Ga)
- **Sturtian**, ~717–661 Ma
- **Marinoan**, ~650–635 Ma

=== scenarios ===
- **Modern Earth** — Sun 100% · CO₂ 420 ppm · volcanism 1× · basalt 0% · modern continents
- **[Neoproterozoic](tip:neo-scenario)** — Sun 94% · CO₂ 420 ppm · volcanism 0.5× · basalt 7% · low-latitude supercontinent
- **Paleoproterozoic** (no preset) — Sun 83% · continents, CO₂ and outgassing poorly known · likely trigger: loss of a methane greenhouse as oxygen rose, ~2.4 Ga (not in this model)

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
## Model details and sources

### Energy balance

- 90 latitude bands, 2° each; annual means (no seasons). Band $i$ has land fraction $f_i$ and temperature $T_i$; $x_i = \sin\varphi_i$.

\[ C_i \frac{dT_i}{dt} = Q\,s(x_i)\,(1-\alpha_i) \;-\; \big(A - \Delta F + B\,T_i\big) \;-\; C_{\rm tr}\,(T_i - \bar T) \]

- Sunlight by latitude: $s(x) = 1 - 0.241\,(3x^2 - 1)$; $Q = 340$ W m⁻² × solar % (North et al. 1981).
- Outgoing longwave: $A + BT$; $A = 196$ W m⁻², $B = 2.1$ W m⁻² °C⁻¹ at 420 ppm (form and $B$: North et al. 1981).
- CO₂ forcing: $\Delta F = 5.35 \ln(c/420)$ (Myhre et al. 1998), plus $0.39[\ln(c/420)]^2$ above 420 ppm (Byrne & Goldblatt 2014).
- Heat transport toward the global mean: $C_{\rm tr} = 2.7$ W m⁻² °C⁻¹ (form: Budyko 1969).
- Heat capacity: ocean 8 W yr m⁻² °C⁻¹ (~60 m mixed layer); land 0.5.
- Planetary albedo (including clouds): ocean 0.28, land 0.35, ice 0.65. Model values.
- Ice: sea ice below −1 °C, land ice below −8 °C annual mean, partial cover within ±3 °C of each threshold. Model values.

\[ \alpha_i = f_i\big[(1-\ell_i)\,0.35 + \ell_i\,0.65\big] + (1-f_i)\big[(1-o_i)\,0.28 + o_i\,0.65\big] \]

- $\ell_i$, $o_i$: ice-covered fractions of land and ocean in band $i$.

### Carbon cycle

- Volcanic CO₂: $V_0 = 0.044$ ppm yr⁻¹ (8 × 10¹² mol C yr⁻¹; within the 0.13–0.44 Gt CO₂ yr⁻¹ range of Gerlach 2011). Half is released under the sea. Model value.
- Weathering: temperature e-folding 13.7 °C and CO₂ exponent 0.3 (Walker et al. 1981). Zero on ice-covered land.

\[ W = k\,(1 + 7b)\,V_0 \left(\frac{c}{420}\right)^{0.3} \sum_i w_i\, f_i\,(1-\ell_i)\, e^{(T_i - 15)/13.7} \]

- $w_i$: area fraction of band $i$. $b$: fraction of land that is fresh basalt. $k$: set so $W = V$ for modern Earth at 280 ppm.
- Fresh basalt weathers 8× faster than average crust (Dessert et al. 2003).
- Ocean CO₂ $O$ (atmospheric-ppm equivalent): equilibrium $O = 0.5\,c$; equilibrates in ~1000 yr over open water; exchange through 10% of ice-covered area. Model values.

\[ \frac{dc}{dt} = 0.5\,V - W + E, \qquad \frac{dO}{dt} = 0.5\,V - E, \qquad E = \frac{O - 0.5\,c}{1.5}\,\frac{\text{contact}}{1000\ \text{yr}} \]

### Neoproterozoic scenario

- Sun 94%: luminosity at 700 Ma (Gough 1981).
- Low-latitude supercontinent: Rodinia (Li et al. 2008).
- Fresh basalt 7% of land: Franklin large igneous province, ~717 Ma, at the Sturtian onset (Macdonald et al. 2010); 7% is the size of the largest known province (CAMP).
- Volcanism 0.5×: continental-arc minimum in the Cryogenian (McKenzie et al. 2016).
- Sun and continents are from independent evidence. Volcanism and basalt are set at the ends of the plausible range: the model freezes only with both. With 1× volcanism, or with Franklin's 1.5% of basalt, it does not.

### Paleoproterozoic (no preset)

- Sun 83%: luminosity at 2.4 Ga (Gough 1981).
- Likely trigger: collapse of a methane greenhouse after the rise of atmospheric oxygen (Kopp et al. 2005). The model has no methane.

### Model results

- Freezes below ~190 ppm CO₂ (94% Sun, low-latitude supercontinent).
- Thaws at ~0.24 bar CO₂. Published estimates: 0.1 to over 0.3 bar (Pierrehumbert et al. 2011).
- Neoproterozoic scenario: frozen for ~16 Myr.
- Warming per doubling of CO₂: ~1.9 °C. IPCC likely range: 2.5–4 °C (IPCC 2021).

### Limitations

- No seasons, rainfall, sea-ice motion, or ocean circulation.
- Only the land fraction in each band matters, not continent shape or longitude.
- No orbital cycles or ice-sheet growth, so no Pleistocene ice ages. For those, see [Orbital cycles and ice ages](https://judithhubbard.github.io/iceages/).
- The ocean stores ~100× less carbon than the real ocean, so CO₂ adjusts in ~10 kyr rather than hundreds of kyr.

### References

- Budyko, M. I. (1969). The effect of solar radiation variations on the climate of the Earth. *Tellus* 21, 611–619. [doi:10.3402/tellusa.v21i5.10109](https://doi.org/10.3402/tellusa.v21i5.10109)
- Byrne, B. & Goldblatt, C. (2014). Radiative forcing at high concentrations of well-mixed greenhouse gases. *Geophysical Research Letters* 41, 152–160. [doi:10.1002/2013GL058456](https://doi.org/10.1002/2013GL058456)
- Dessert, C. et al. (2003). Basalt weathering laws and the impact of basalt weathering on the global carbon cycle. *Chemical Geology* 202, 257–273. [doi:10.1016/j.chemgeo.2002.10.001](https://doi.org/10.1016/j.chemgeo.2002.10.001)
- Gerlach, T. (2011). Volcanic versus anthropogenic carbon dioxide. *Eos* 92, 201–202. [doi:10.1029/2011EO240001](https://doi.org/10.1029/2011EO240001)
- Gough, D. O. (1981). Solar interior structure and luminosity variations. *Solar Physics* 74, 21–34. [doi:10.1007/BF00151270](https://doi.org/10.1007/BF00151270)
- IPCC (2021). *Climate Change 2021: The Physical Science Basis*. Working Group I contribution to the Sixth Assessment Report. Cambridge University Press.
- Kopp, R. E. et al. (2005). The Paleoproterozoic snowball Earth: A climate disaster triggered by the evolution of oxygenic photosynthesis. *PNAS* 102, 11131–11136. [doi:10.1073/pnas.0504878102](https://doi.org/10.1073/pnas.0504878102)
- Li, Z. X. et al. (2008). Assembly, configuration, and break-up history of Rodinia: A synthesis. *Precambrian Research* 160, 179–210. [doi:10.1016/j.precamres.2007.04.021](https://doi.org/10.1016/j.precamres.2007.04.021)
- Macdonald, F. A. et al. (2010). Calibrating the Cryogenian. *Science* 327, 1241–1243. [doi:10.1126/science.1183325](https://doi.org/10.1126/science.1183325)
- McKenzie, N. R. et al. (2016). Continental arc volcanism as the principal driver of icehouse-greenhouse variability. *Science* 352, 444–447. [doi:10.1126/science.aad5787](https://doi.org/10.1126/science.aad5787)
- Myhre, G. et al. (1998). New estimates of radiative forcing due to well mixed greenhouse gases. *Geophysical Research Letters* 25, 2715–2718. [doi:10.1029/98GL01908](https://doi.org/10.1029/98GL01908)
- North, G. R., Cahalan, R. F. & Coakley, J. A. (1981). Energy balance climate models. *Reviews of Geophysics* 19, 91–121. [doi:10.1029/RG019i001p00091](https://doi.org/10.1029/RG019i001p00091)
- Pierrehumbert, R. T. et al. (2011). Climate of the Neoproterozoic. *Annual Review of Earth and Planetary Sciences* 39, 417–460. [doi:10.1146/annurev-earth-040809-152447](https://doi.org/10.1146/annurev-earth-040809-152447)
- Walker, J. C. G., Hays, P. B. & Kasting, J. F. (1981). A negative feedback mechanism for the long-term stabilization of Earth's surface temperature. *Journal of Geophysical Research* 86, 9776–9782. [doi:10.1029/JC086iC10p09776](https://doi.org/10.1029/JC086iC10p09776)

=== tips ===
time: Model years since the last restart or scenario change.
global-t: Annual-mean surface temperature averaged over all latitude bands, weighted by area.
co2-air: Atmospheric CO₂. Rises with volcanic input, falls with weathering, and exchanges with the ocean.
ocean-co2: CO₂ held in the ocean beyond equilibrium with the air, given as the ppm it would add to the atmosphere. It builds up under sea ice from submarine volcanism and is released when the ice breaks up.
ice-cover: Percentage of Earth's surface covered by land ice or sea ice.
sea-ice-edge: Lowest latitude in each hemisphere where the ocean is mostly ice-covered. "none" means no sea ice.
land-ice-edge: Lowest latitude in each hemisphere where land is mostly ice-covered. "none" means no land ice.
removal-input: CO₂ removed by weathering ÷ CO₂ added by volcanoes. Above 1: CO₂ falling. Below 1: CO₂ rising. 1: in balance.
adaptive: The model takes long steps when little is changing and short steps during rapid change.
step: Model time per animation frame (about 16 frames per second).
solar: Brightness of the Sun as a percentage of today. About 94% at 700 Ma and 83% at 2.4 Ga.
co2-slider: Sets atmospheric CO₂ directly. The carbon cycle continues from the new value. Modern Earth is in balance at 280 ppm.
volcanic: Volcanic CO₂ input relative to today (1× = 0.044 ppm per year). Half goes to the air, half to the ocean.
basalt: Fraction of land that is fresh flood basalt, which weathers about 8× faster than average crust and so removes CO₂ faster. For scale: Franklin 1.5% of land, Siberian Traps 5%, CAMP 7%.
neo-scenario: Sun and continent position come from independent evidence. Volcanism (0.5×) and basalt (7%) are set at the ends of the plausible range; the model freezes only with both. With Franklin's mapped 1.5% of basalt, CO₂ settles near 220 ppm and ice stops at ~38% cover.
