# Snowball Earth Model

An interactive latitude-band energy balance model of Earth's climate with land and ocean, an ice–albedo feedback, and a slow carbon cycle (volcanic CO₂ input, silicate weathering, an ocean CO₂ reservoir). Built for EAS 3010.

Use the GitHub Pages site. To run it locally, serve the folder (`python3 -m http.server`) rather than opening `index.html` directly, since the page loads its text from `text.md`.

All page text (intro, notes, captions, equations) is in `text.md`. Edit it on GitHub and commit; the site updates in a minute or two.

- Adjust the Sun, CO₂, volcanic rate, flood-basalt cover, and continent layout
- Watch the ice line respond on a rotating globe, with temperature by latitude, time series, and the temperature–CO₂ hysteresis loop
- Two scenarios: Modern Earth, and a Neoproterozoic Snowball cycle

Model equations and all parameter values are listed at the bottom of the page. The only external dependency is MathJax (loaded from cdnjs) for rendering the equations.
