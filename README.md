# BIOSAFE — Laboratory Safety Challenge (v2)

A responsive, installable Progressive Web App prototype for university-level biosafety learning.

## Run locally
Open `index.html` in a modern browser for basic gameplay. For PWA installation and service-worker caching, serve over HTTPS or localhost:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000

## Install after HTTPS deployment
- Android: Chrome → Install app / Add to Home screen.
- iOS/iPadOS: Safari → Share → Add to Home Screen.
- Windows: Edge/Chrome → Install app.
- macOS: Safari Add to Dock (supported recent versions), or Chrome/Edge app installation.

## Included in v2
- 10 learning modules with randomized question order (30 scenario-based questions)
- Immediate explanations and scoring
- Local progress, best accuracy and module records
- Virtual laboratory activity hub
- PPE decision challenge
- Hazard spotting exercise
- Safety-principle matching activity
- Branching decision scenario
- Learning analytics dashboard
- PWA manifest and service-worker caching
- Responsive touch, mouse and keyboard-friendly controls
- Optional sound feedback

## Important
This is an educational prototype, not a substitute for institutional training, risk assessment, approved SOPs, biosafety officer advice, occupational health advice or applicable law. Have a qualified biosafety professional review and approve content before formal deployment. The completion record is not an accredited qualification or competency certification.

## Further production work
Add professional review and citations to each learning item; test accessibility and browser/device compatibility; add more scenarios and a validated institutional assessment workflow if required.
