
# Document Tracker Analytics and Recommendation System

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange)
![Graphviz](https://img.shields.io/badge/Network-Graphviz-blue)
![Tests](https://img.shields.io/badge/Functional%20Tests-20%2F20-brightgreen)
![Dataset](https://img.shields.io/badge/Records%20Tested-400K-brightgreen)
![Interface](https://img.shields.io/badge/Interface-CLI%20%7C%20GUI-purple)

## Overview

A Python-based data analytics and recommendation system designed to analyse document engagement, readership patterns and user behaviour from large-scale JSON event datasets.

The application transforms anonymized document interaction data into actionable insights through geographical analysis, browser usage analysis, reader profiling, shared-readership recommendations and relationship network visualization.

The system features a modular analytical engine accessible through both a command-line interface (CLI) and an interactive Tkinter graphical user interface (GUI).

**Development Period:** October 2025 – November 2025

## Key Features

### Geographic Readership Analytics

- Analyse document views by country.
- Aggregate readership distributions by continent.
- Map ISO country codes to geographical regions.
- Generate statistical histograms for readership distribution.

### Browser Usage Analytics

- Analyse complete browser user-agent strings.
- Classify browsers using heuristic string matching.
- Identify browser usage patterns and distributions.
- Visualize browser popularity using Matplotlib.

### Reader Behaviour Analysis

- Aggregate document reading durations across individual readers.
- Identify the top 10 readers based on cumulative reading time.
- Analyse document engagement and readership activity.

### Document Recommendation System

- Identify unique readers associated with a target document.
- Discover related documents through shared readership patterns.
- Calculate recommendation scores based on reader overlap.
- Rank and retrieve the top 10 related documents.
- Support configurable recommendation sorting strategies.

### Relationship Network Visualization

- Generate document-reader relationship graphs.
- Represent relationships between documents and their readers.
- Generate Graphviz-compatible DOT files.
- Support colour-coded nodes and hierarchical graph structures.

### Dual Application Interfaces

- Interactive Tkinter desktop application.
- Command-line interface for automated analytical operations.
- Shared analytical engine across both interfaces.
- Input validation, error handling and status feedback.

## System Architecture

```mermaid
flowchart TD
    A[JSON Event Dataset] --> B[Streaming JSON Parser]
    B --> C[Record Validation]
    C --> D[In-Memory Data Store]
    D --> E[Document Tracker Engine]

    E --> F[Geographic Analytics]
    E --> G[Browser Analytics]
    E --> H[Reader Profiling]
    E --> I[Recommendation Engine]

    I --> J[Reader Overlap Scoring]
    J --> K[Ranked Recommendations]
    J --> L[Relationship Graphs]

    F --> M[Matplotlib Visualization]
    G --> M

    E --> N[Command-Line Interface]
    E --> O[Tkinter GUI]
```

The application follows a modular architecture that separates analytical processing from user interface components.

| Component | Responsibility |
|---|---|
| Document_Tracker | Core data processing and analytical operations |
| Document_tracker_GUI | Graphical interface and user interaction |
| Data Processing Layer | JSON parsing, validation and data loading |
| Recommendation Engine | Reader overlap analysis and document ranking |
| Visualization Layer | Statistical charts and relationship graphs |
| CLI | Argument parsing and analytical task execution |

## Recommendation Algorithm

The recommendation engine implements a shared-readership approach to identify related documents based on historical reader interactions.

The algorithm operates through three primary stages:

1. **Reader Identification:** Retrieve the unique readers associated with a target document.
2. **Document Discovery:** Identify other documents accessed by those readers.
3. **Relationship Scoring:** Calculate shared-reader counts and rank candidate documents accordingly.

The recommendation score for a candidate document is calculated as:

$$
Score(d_t,d_c)=|R(d_t)\cap R(d_c)|
$$

Where:

- `d_t` represents the target document.
- `d_c` represents a candidate document.
- `R(d)` represents the set of readers associated with a document.

Documents with higher shared-reader counts receive higher recommendation rankings.

This approach enables behavioural recommendations without requiring document content analysis or machine learning model training.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core application development |
| JSON | Event data ingestion and parsing |
| Collections.Counter | Frequency analysis |
| Collections.defaultdict | Reading-time aggregation |
| Python Sets | Reader-document relationship mapping |
| Matplotlib | Statistical charts and histograms |
| Graphviz | Relationship network visualization |
| Tkinter | Desktop graphical user interface |
| argparse | Command-line argument processing |

## Data Processing Pipeline

1. Load the JSON event dataset.
2. Parse individual event records.
3. Validate records and handle malformed entries.
4. Store validated records in memory.
5. Execute the selected analytical operation.
6. Aggregate and rank analytical results.
7. Generate console outputs, statistical charts or relationship graphs.

The implementation uses Python's built-in data structures to support efficient frequency counting, aggregation and relationship mapping.

## Performance and Validation

The application was evaluated using functional test cases and large-scale document tracking datasets.

| Metric | Result |
|---|---|
| Maximum successfully tested dataset | 400,000 event records |
| Documented functional tests | 20 |
| Functional tests passed | 20 |
| Functional test pass rate | 100% |
| Selected analytical task execution time | Approximately 2–5 seconds |
| Performance test dataset | 100,000+ event records |
| Supported interfaces | CLI and GUI |
| Validated operating systems | Windows and macOS |

Performance measurements represent the original project testing environment and may vary depending on hardware, dataset characteristics and analytical operations.

## Functional Testing

The application successfully passed all 20 documented functional test cases.

Testing covered:

- Application initialization.
- Command-line interface functionality.
- Valid and invalid dataset loading.
- Malformed JSON handling.
- Document UUID validation.
- Country and continent analysis.
- Browser classification.
- Reader profiling and ranking.
- Document recommendation accuracy.
- Relationship graph generation.
- Sequential analytical task execution.
- Large dataset processing.
- Error recovery and application stability.

## Installation

### Prerequisites

- Python 3.8 or later.
- Matplotlib.
- Tkinter.
- Graphviz for rendering relationship graphs.

Install Matplotlib:

```bash
pip install matplotlib
```

Graphviz can be installed from:

https://graphviz.org/download/

Ensure Graphviz is available in your system PATH.

## Usage

### Graphical User Interface

Launch the application:

```bash
python F21_SC_CW2_Group20.py
```

1. Browse and select a JSON dataset.
2. Load the dataset.
3. Enter the required document or visitor UUID.
4. Select an analytical operation.
5. Explore the generated results, charts or relationship graphs.

### Command-Line Interface

```bash
python F21_SC_CW2_Group20.py -u USER_UUID -d DOC_UUID -t TASK_ID -f FILE_NAME
```

### Command-Line Arguments

| Argument | Description |
|---|---|
| `-u`, `--user` | Visitor UUID |
| `-d`, `--doc` | Document UUID |
| `-t`, `--task` | Analytical task identifier |
| `-f`, `--file` | JSON dataset path |

### Available Analytical Tasks

| Task ID | Analytical Operation |
|---|---|
| 2a | Document views by country |
| 2b | Document views by continent |
| 3a | Complete browser user-agent analysis |
| 3b | Simplified browser distribution |
| 4 | Top 10 reader profiles |
| 5d | Top 10 related document recommendations |
| 6 | Document-reader relationship graph |

### Example

Analyse geographical readership distribution:

```bash
python F21_SC_CW2_Group20.py -f data.json -t 2a -d DOCUMENT_UUID
```

Generate document recommendations:

```bash
python F21_SC_CW2_Group20.py -f data.json -t 5d -d DOCUMENT_UUID
```

## Engineering Concepts

The project demonstrates practical implementation of:

- Object-oriented programming.
- Modular software architecture.
- Large-scale JSON data processing.
- Behavioural data analytics.
- Set-based recommendation algorithms.
- Configurable ranking strategies.
- Statistical data visualization.
- Network relationship modelling.
- Exception handling and input validation.
- Functional software testing.
- Cross-platform application development.

## Current Limitations

- Validated records are retained in memory, limiting scalability for multi-million-record datasets.
- Reader-overlap calculations become computationally expensive as dataset size increases.
- Single-threaded execution can affect responsiveness during intensive analytical operations.
- Browser classification relies on heuristic user-agent string matching.
- External Graphviz installation is required for graph rendering.

## Future Enhancements

- Database-backed event storage using SQLite or PostgreSQL.
- Incremental and batch-based data processing.
- Optimized reader-document indexing.
- Parallel and asynchronous analytical processing.
- Advanced collaborative filtering algorithms.
- Interactive web-based analytics dashboard.
- REST API integration using FastAPI.
- Docker-based deployment.
- Automated performance benchmarking.

## Potential Applications

- Digital publishing analytics.
- Content recommendation platforms.
- Digital library management.
- User engagement monitoring.
- Behavioural analytics.
- Content discovery systems.
- Document readership intelligence.

## Project Background

This project was developed collaboratively as part of an academic software development project at Heriot-Watt University.

The implementation demonstrates the practical application of Python programming, data analytics, recommendation algorithms, software engineering principles and visualization techniques to document interaction datasets.

## Author and Contributions

**Afwadh Vezhapilly Basheer**

Project contributor with involvement in:

- Python-based data processing and analytical functionality.
- Geographic readership and browser usage analysis.
- Reader-overlap-based recommendation algorithms.
- Statistical and relationship network visualization.
- Application interface development and functional validation.

## Acknowledgements

Developed collaboratively as part of an academic team project. Credit is extended to all original project contributors.
