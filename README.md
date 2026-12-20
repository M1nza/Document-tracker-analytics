# Document Tracker Analytics

A Python desktop and command-line application for analysing document views, browser usage and reading time. Its recommendation engine ranks related documents by shared readers and can export those relationships as a graph.

```mermaid
flowchart LR
    A["Line-delimited JSON events"] --> B["Parse and validate records"]
    B --> C["In-memory event store"]
    C --> D["Geography, browsers and reading time"]
    C --> E["Shared-reader counts"]
    E --> F["Ranked documents and Graphviz DOT"]
    D --> G["CLI or Tkinter with Matplotlib"]
    F --> G
```

## How recommendations work

The engine collects distinct visitors to the target document. For each other document those visitors read, it counts the distinct visitors in common and returns the highest-ranked candidates. The optional visitor argument scopes the relationship analysis for a particular reader. Ranking uses observed interactions and requires neither document text nor a trained model.

## Try the included sample

Use Python with Tkinter support. Matplotlib is imported by the CLI and desktop app. Graphviz is needed only to render the generated DOT file into an image.

```sh
python -m pip install matplotlib
python F21_SC_CW2_Group20.py --help
python F21_SC_CW2_Group20.py -f sample_tiny.json -t 4
```

Run `python F21_SC_CW2_Group20.py` without arguments to open the GUI. After loading a sample, the app shows a document and visitor UUID from the data for use in document-specific tasks.

| Task | Output |
| --- | --- |
| `2a`, `2b` | Views by country or continent for the selected document |
| `3a`, `3b` | Full user-agent counts or browser-family counts |
| `4` | Top readers by cumulative reading time |
| `5d`, `6` | Shared-reader recommendations or a relationship graph |

The implementation is in [F21_SC_CW2_Group20.py](F21_SC_CW2_Group20.py), with two event samples, [sample_tiny.json](sample_tiny.json) and [sample_small.json](sample_small.json).

## Original evaluation

The original project notes report processing up to **400,000 events**, passing **20 of 20 documented functional cases**, and taking roughly **2–5 seconds** for selected operations on datasets above 100,000 records. These are historical results under the original run conditions. The checkout contains sample data and the application, but no automated suite for those 20 cases.

Records are read one line at a time, then held in memory. Browser classification uses user-agent heuristics. Recommendation coverage depends on how much readership history is available.

*Academic software development project completed at Heriot-Watt University. The original group-project context is retained.*
