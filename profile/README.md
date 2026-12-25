<p align="center">
  <a href="https://layent-architecture.clickaround8.workers.dev/en"><img src="assets/banner.png" alt="LAYENT — AI agents for architectural design" width="100%"></a>
</p>

<h3 align="center">From a parcel number to floor plans, facades and a proposal deck.</h3>

<p align="center">
  <a href="https://layent-architecture.clickaround8.workers.dev/en"><img src="https://img.shields.io/badge/Website-1c1b19?style=for-the-badge" alt="Website"></a>
  <a href="https://layent-architecture.clickaround8.workers.dev/en/works"><img src="https://img.shields.io/badge/Tech_blog-7048a8?style=for-the-badge" alt="Tech blog"></a>
  <a href="mailto:layentlabs@gmail.com"><img src="https://img.shields.io/badge/Contact-3f78b5?style=for-the-badge" alt="Contact"></a>
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

<br>

Layent builds a team of AI agents for the early stages of building design. Each agent owns one job, such as reading the site, checking building code, laying out parking or drawing floor plans, and hands its result to the next.

**AI proposes. Programs measure and check.** Dimensions, areas and code limits are calculated by programs. Anything that could not be confirmed is marked as unconfirmed.

<table>
<tr>
<td width="50%"><img src="assets/scene.gif" alt="Scene Agent" width="100%"></td>
<td width="50%"><img src="assets/elevation.gif" alt="Elevation Agent" width="100%"></td>
</tr>
</table>

## Agents

<table>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/reading-land"><img src="assets/site.gif" alt="Site Context Agent" width="100%"></a>
<b>Site Context Agent</b><br>
<sub>Takes a parcel number and gathers the boundary, roads, terrain and zoning.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/law-as-graph"><img src="assets/law.gif" alt="Law Agent" width="100%"></a>
<b>Law Agent</b><br>
<sub>Finds the rules that apply to a site, calculates coverage, floor area ratio and storeys, and cites the articles.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/parking-first"><img src="assets/masterplan.gif" alt="Master Plan Agent" width="100%"></a>
<b>Master Plan Agent</b><br>
<sub>Places the building, vehicle access, surface and basement parking, and the ramp together.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/not-an-image"><img src="assets/mass.gif" alt="Mass Agent" width="100%"></a>
<b>Mass Agent</b><br>
<sub>Creates several building volumes for a site and compares them.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/floor-plans"><img src="assets/plan.gif" alt="Plan Agent" width="100%"></a>
<b>Plan Agent</b><br>
<sub>Takes a building mass and draws plans with cores, corridors and workspaces for each floor.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/unit-partition"><img src="assets/kmass.gif" alt="KMass Agent" width="100%"></a>
<b>KMass Agent</b><br>
<sub>Divides one floor plate into dwelling units of the requested sizes.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/one-column"><img src="assets/structure.gif" alt="Structure Agent" width="100%"></a>
<b>Structure Agent</b><br>
<sub>Lays out columns and beams from an architect&#x27;s request, then finds and fixes conflicts with driving aisles.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/one-mass-seven-faces"><img src="assets/elevation-still.jpg" alt="Elevation Agent" width="100%"></a>
<b>Elevation Agent</b><br>
<sub>Creates facades with different windows, louvres and materials without changing the building form.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/one-scene"><img src="assets/scene-still.jpg" alt="Scene Agent" width="100%"></a>
<b>Scene Agent</b><br>
<sub>Builds one 3D model of the design and every building and road within 300 m of the site.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/proposal-deck"><img src="assets/deck.gif" alt="Pascal Agent" width="100%"></a>
<b>Pascal Agent</b><br>
<sub>Collects design results into a PPTX proposal that can be edited directly.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/en/works/agents-that-stop"><img src="assets/orchestrator.gif" alt="Orchestrator Agent" width="100%"></a>
<b>Orchestrator Agent</b><br>
<sub>Takes a user request, calls the agents it needs in order, checks their results and passes them on.</sub>
</td>
<td width="33%" valign="top" align="center">
<br><br><a href="https://layent-architecture.clickaround8.workers.dev/en/works"><b>Read all 11 articles →</b></a>
</td>
</tr>
</table>

## Results

| | Measured result | Article |
| --- | --- | --- |
| **Law** | 74 laws linked as a graph of **38,129 provisions** | [Read](https://layent-architecture.clickaround8.workers.dev/en/works/law-as-graph) |
| **Plan** | Buildings passing every check: **6 → 9 of 10**. Total run time: **234 → 109 min** | [Read](https://layent-architecture.clickaround8.workers.dev/en/works/floor-plans) |
| **Structure** | **62 → 34 columns** after an architect's request to clear the driving aisles | [Read](https://layent-architecture.clickaround8.workers.dev/en/works/one-column) |
| **Master Plan** | **7 layouts** compared, each with 50 parking spaces | [Read](https://layent-architecture.clickaround8.workers.dev/en/works/parking-first) |
| **Pascal** | A **37-slide** editable PPTX generated from design data | [Read](https://layent-architecture.clickaround8.workers.dev/en/works/proposal-deck) |

The Plan figures come from three runs on the same ten buildings. Some checks became warnings between runs, which also helped the count. Every article also lists what failed and what is still untested.

## How the agents work together

<p align="center"><img src="assets/system.png" alt="System architecture: inputs, orchestrator, planning agents, design agents, review and output" width="100%"></p>

The Orchestrator sends work to each agent, checks the answer and stores it with its version. When a check fails, the work goes back to the agent responsible. A person makes the final choice.

## Contact

The agents are in development and their source code is private. For a demo or a collaboration, write to **[layentlabs@gmail.com](mailto:layentlabs@gmail.com)**.
