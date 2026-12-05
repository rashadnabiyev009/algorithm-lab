# 🧠 Algorithm Lab

**An interactive pathfinding visualizer and an exploratory study of human maze-solving efficiency.**

[🎮 Play the Game](https://rashadnabiyev009.github.io/algorithm-lab/) · [📊 Research Dashboard](https://rashadnabiyev009.github.io/algorithm-lab/research.html) · [📄 Research Paper (PDF)](Algorithm_Lab_Final_Research_Paper%20%282%29.pdf)

## Overview

Algorithm Lab is a bilingual (Azerbaijani/English) browser application that combines a maze game, visual explanations of graph-search algorithms, reproducible algorithm experiments, and a voluntary study of human pathfinding.

The central research question is:

> **How is maze size associated with human pathfinding efficiency relative to shortest paths calculated by Breadth-First Search (BFS)?**

The project is an **independent student software and exploratory research project**, not a peer-reviewed publication.

## Key Features

| Feature | What it does |
| --- | --- |
| 🎮 Interactive mazes | Play procedurally generated 9×9, 13×13, and 17×17 mazes using on-screen or keyboard controls. |
| 🔍 Algorithm visualization | Watch BFS, DFS, and A* explore the maze and display their routes. |
| ⚖️ Algorithm comparison | Compare explored cells, path lengths, and approximate JavaScript execution times. |
| 🧪 Reproducible experiments | Run seeded batches of mazes and export algorithm-level trial data to CSV. |
| 🤝 Voluntary research participation | Players can opt into anonymous research-result collection before playing. |
| 🔄 Automatic results | For opted-in browsers, the first three completed mazes are submitted automatically; play remains unlimited. |
| 📊 Research Dashboard | Explore aggregated game metrics, maze-size comparisons, and daily trends. |
| 🌐 AZ / EN | Switch between Azerbaijani and English. |
| 📱 Mobile support | Touch controls, including an iPhone double-tap zoom mitigation for gameplay buttons. |

## Pathfinding Algorithms

| Algorithm | How it works | Guarantees a shortest path? |
| --- | --- | --- |
| **BFS** | Explores an unweighted graph level by level. | **Yes**, for the grid's equal-cost moves. |
| **DFS** | Explores deeply before backtracking. | **No**. |
| **A\*** | Prioritizes estimated total cost; this project uses Manhattan distance. | **Yes**, under the standard admissible/consistent heuristic assumptions for this grid. |

The visual comparisons use the same maze for all three algorithms. Runtime measurements are implementation- and device-dependent; they are not controlled cross-hardware benchmarks.

## Research Study

### Research question and hypothesis

**Research question:** How does maze size relate to human route efficiency compared with BFS-optimal paths?

**Initial hypothesis:** Human pathfinding efficiency decreases as maze size increases.

### Measurement

For each successfully completed maze:

**Path efficiency (%) = (BFS optimal steps ÷ player steps) × 100**

A score of **100%** means the player followed a shortest route. Values below 100% reflect additional steps relative to the BFS optimum.

Other recorded measures include completion time, excess steps, and whether the player used an optimal-length path. Maze size is a proxy for task scale, **not a complete measure of structural difficulty**.

### Data collection and cleaning

- **145** game submissions were exported for the study.
- **4** author-run development tests were excluded before the reported analysis.
- **141** volunteer game trials were retained: **35** from the earlier version and **106** from the newer version.
- The researcher reports **more than 50 volunteers** through recruitment records. This is a reported participant estimate, **not a count verified by the database**.
- Repeated trials from one person/browser are possible; **141 trials do not equal 141 independent participants**.
- The researcher reported that no minors took part. Individual ages were not independently verified by the software.

### Descriptive results

| Maze size | Retained trials | Mean path efficiency |
| --- | ---: | ---: |
| 9×9 | 25 | 94.5% |
| 13×13 | 99 | 93.1% |
| 17×17 | 17 | 89.5% |
| **Total** | **141** | **92.9%** |

The pooled descriptive means decrease with maze size. **However, the 106-trial newer-version subset did not follow the same monotonic pattern** (its 17×17 mean was 95.8%). The groups are unequal in size, and participants could contribute multiple runs.

**Interpretation:** These data do **not** establish that increasing maze size necessarily causes lower human pathfinding efficiency. The study instead highlights the importance of maze structure, sampling, repeated trials, and collection-version differences when interpreting navigation performance.

### Read the research paper

📄 **[Human Pathfinding Efficiency Across Maze Sizes: An Exploratory Comparison with BFS-Optimal Paths (PDF)](Algorithm_Lab_Final_Research_Paper%20%282%29.pdf)**

*Independent exploratory pilot study · December 2026 · Not peer-reviewed.*

## Research Dashboard

**[Open Research Dashboard](https://rashadnabiyev009.github.io/algorithm-lab/research.html)**

The dashboard provides aggregated submission counts, path-efficiency measures, completion times, optimal-route frequency, maze-size comparisons, and date/version filters. It also supports local CSV-based analysis.

**Important:** The live dashboard can reflect all available submissions, including development runs, whereas the **research paper uses the screened set of 141 trials**. For the study's published findings, refer to the paper rather than assuming that live counts match the cleaned dataset.

## How the System Works

1. The browser displays a generated maze and lets the player navigate it.
2. BFS, DFS, and A* can analyze the maze for visualization or experiments.
3. Research participation is optional and is selected before playing.
4. For opted-in users, a completed research maze triggers automatic result submission to a Supabase Edge Function.
5. The server processes and validates the submission, and eligible results are stored in the research database.
6. A separate summary endpoint exposes aggregate statistics to the public dashboard.

**Current submission rule:** An opted-in browser can contribute up to **three completed research-game results**; it can continue playing after that without contributing further results. This limit is associated with an anonymous browser identifier, **not a reliably verified individual person**. Clearing browser data or changing devices may produce a new identifier.

## Technology

- **Frontend:** HTML, CSS, vanilla JavaScript
- **Algorithms:** BFS, DFS, A* with Manhattan-distance heuristic
- **Backend and storage:** Supabase PostgreSQL and Edge Functions
- **Deployment:** GitHub Pages
- **Research outputs:** CSV summaries, statistical analysis, and an English-language PDF manuscript

The public repository contains the browser application, research dashboard, this README, and the research paper. Supabase functions and database configuration are deployed separately and are not fully reproduced in the current repository.

## Run Locally

1. Clone or download this repository.
2. Open `index.html` in a browser (or serve the directory with a local static web server).
3. Open `research.html` to view the dashboard interface.

Algorithm visualizations and local experiments run in the browser. **Live research submissions and aggregate retrieval depend on the configured Supabase backend**; opening a local HTML file does not recreate that backend.

## Responsible Research and Limitations

- Participation is voluntary, with a choice to play without research submission.
- The game does not ask participants to enter a name or email address, although anonymous browser identifiers and technical service logs can still carry privacy implications.
- Individual-level research rows and browser identifiers are **not published** in this repository. Public reporting uses aggregate results.
- Recruitment was non-random and the sample is not representative of the general population.
- Older and newer application versions collected results differently; cross-version comparisons should be treated carefully.
- Maze dimensions alone do not capture all differences in maze structure or route complexity.
- Completed trials omit abandoned attempts, and completion times depend on users' devices and circumstances.
- Multiple runs may come from the same participant, so standard independent-observation assumptions may not hold.
- This project is **exploratory**; observed associations are not evidence of a causal effect.

## Project Links

- **Live game:** https://rashadnabiyev009.github.io/algorithm-lab/
- **Research dashboard:** https://rashadnabiyev009.github.io/algorithm-lab/research.html
- **Research paper:** [Open PDF](Algorithm_Lab_Final_Research_Paper%20%282%29.pdf)
- **Source code:** https://github.com/rashadnabiyev009/algorithm-lab

## Author and Transparency

**Rashad Nabiyev** — Independent Student Developer and Researcher

The project involved AI-assisted development and writing support. The author is responsible for reviewing the implementation, interpreting the reported data, and ensuring the accuracy of public claims.

---

*Algorithm Lab connects algorithm visualization with measurable questions about human problem-solving. Its research findings are presented transparently, including results that do not consistently support the initial hypothesis.*
