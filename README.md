# Functional Release Planner

Static HTML prototype for automotive system engineering release planning.

## Run

Open `index.html` directly in a modern browser, or serve this directory using `python3 -m http.server 8000`. No dependencies or build step are needed.

For GitHub Pages, enable Settings → Pages → Deploy from a branch → main / (root).

## Model

- Vehicle feature, feature and function (feature/subfeature) describe functional scope.
- Functions have direct many-to-many SW component allocations.
- Capabilities monitor functional scope and have a target release; monitored milestones may span multiple releases.
- Function milestones contain target, scope, status and forecast.
- Grouping is a presentation choice, not a new Jira entity.

## Dashboard

Release matrix, capability monitoring, traceability, component impact and exceptions. Filter by release, search text or exceptions; group by feature, vehicle feature, capability or component. JSON import/export supports replacing the illustrative dataset. The schema example is available in the application.

## Limitations

Prototype only: no Jira API, persistence or editing UI. Capability and component coverage measure links, not completeness of engineering evidence. Component impact colors reflect function exceptions rather than component status. Milestones after a capability target are review flags, not necessarily errors, because the exact monitored scope may differ. The flat function records use feature and vehicle labels; the demo does not model an arbitrary-depth functional graph. Use synthetic data only in this public repository.
