# Tools and execution

> **December 7, 2026 update:** Katalyse 0.3.0 preserves the 0.2 executable baseline and adds the stable-core recursive return architecture; the target return chain must not be read as a deployed integration. See [Workbench Delivery and Return Gates](Workbench-Delivery-and-Return-Gates). Dated evidence below retains its original scope.

The local workbench registers 27 tool IDs. Twenty-six run locally; one performs explicitly opted-in public bibliographic metadata search. All local sample inputs were tested in the recorded build. Computations are planning and analytical aids, not certified designs or scientific conclusions.

## Job lifecycle

Submit a tool and input with `Idempotency-Key`; optionally link an immutable native subject `{kind,id,revision}`. The worker records input/output digests and package versions. Jobs proceed from queued to running to succeeded or failed; queued/running jobs can be cancelled. A 90-second lease can be reclaimed, at most two attempts are allowed, and a fixed-function child process has a 45-second wall-clock bound. Cancellation fences the result commit, not necessarily immediate termination. No arbitrary code or shell execution is accepted.

Pipelines resolve declared step outputs through a dependency graph. Cycles, recursion and public metadata calls inside pipelines are disallowed. Local results remain working copies; successful execution does not imply Stockage capture or independent validation.

## Tool catalog and runnable sample inputs

The following samples are taken from `docs/implementation/tool-catalog.json`. Use the runtime endpoint `/api/workbench/v1/tools` for the running build.

### `research.randomize`

```json
{
  "subjects": [
    "S1",
    "S2",
    "S3",
    "S4"
  ],
  "groups": [
    "control",
    "treatment"
  ],
  "seed": 42
}
```

### `research.factorial`

```json
{
  "factors": {
    "temperature": [
      20,
      30
    ],
    "pressure": [
      1,
      2
    ]
  },
  "replicates": 2,
  "seed": 42
}
```

### `research.sample-size`

```json
{
  "standardized_effect": 0.5,
  "alpha": 0.05,
  "power": 0.8
}
```

### `engineering.beam`

```json
{
  "length_m": 1,
  "force_n": 100,
  "young_pa": 200000000000.0,
  "inertia_m4": 1e-08,
  "outer_fiber_m": 0.01
}
```

### `engineering.tolerance`

```json
{
  "dimensions": [
    {
      "nominal": 10,
      "tolerance": 0.1
    },
    {
      "nominal": 20,
      "tolerance": 0.2
    }
  ]
}
```

### `engineering.linear-system`

```json
{
  "matrix": [
    [
      2,
      1
    ],
    [
      1,
      3
    ]
  ],
  "rhs": [
    4,
    7
  ]
}
```

### `engineering.rc-filter`

```json
{
  "resistance_ohm": 1000,
  "capacitance_f": 1e-06,
  "frequencies_hz": [
    10,
    100,
    1000
  ]
}
```

### `laboratory.calibration`

```json
{
  "reference": [
    1,
    2,
    3,
    4
  ],
  "measured": [
    1.1,
    2.1,
    2.9,
    4.1
  ]
}
```

### `laboratory.uncertainty`

```json
{
  "components": [
    {
      "name": "instrument",
      "standard_uncertainty": 0.2
    },
    {
      "name": "repeatability",
      "standard_uncertainty": 0.1
    }
  ]
}
```

### `laboratory.measurements`

```json
{
  "rows": [
    {
      "property": "temperature",
      "unit": "C",
      "value": 20
    },
    {
      "property": "temperature",
      "unit": "C",
      "value": 21
    },
    {
      "property": "temperature",
      "unit": "C",
      "missing_reason": "sensor offline"
    }
  ]
}
```

### `fabrication.bom`

```json
{
  "build_quantity": 2,
  "items": [
    {
      "part": "bolt",
      "quantity": 4,
      "stock": 5,
      "unit_cost": 0.5
    }
  ]
}
```

### `fabrication.schedule`

```json
{
  "operations": [
    {
      "id": "cut",
      "duration_hours": 2
    },
    {
      "id": "assemble",
      "duration_hours": 3,
      "after": [
        "cut"
      ]
    }
  ]
}
```

### `data.describe`

```json
{
  "values": [
    1,
    2,
    3,
    4,
    5
  ]
}
```

### `data.regression`

```json
{
  "x": [
    1,
    2,
    3,
    4
  ],
  "y": [
    2,
    4,
    5,
    8
  ]
}
```

### `data.compare-groups`

```json
{
  "a": [
    2,
    3,
    4,
    5
  ],
  "b": [
    4,
    5,
    6,
    7
  ]
}
```

### `data.correlation`

```json
{
  "x": [
    1,
    2,
    3,
    4
  ],
  "y": [
    2,
    3,
    5,
    6
  ]
}
```

### `data.integrate`

```json
{
  "x": [
    0,
    1,
    2
  ],
  "y": [
    0,
    1,
    4
  ]
}
```

### `validation.compare`

```json
{
  "expected": [
    1,
    2,
    3
  ],
  "observed": [
    1.01,
    2.1,
    3
  ],
  "absolute_tolerance": 0.05
}
```

### `validation.evidence-check`

```json
{
  "criteria": [
    {
      "id": "R1",
      "finding": "unverified",
      "evidence": []
    }
  ]
}
```

### `exchange.windows`

```json
{
  "start": "2026-12-01T09:00:00Z",
  "end": "2026-12-01T17:00:00Z",
  "busy": [
    {
      "start": "2026-12-01T10:00:00Z",
      "end": "2026-12-01T12:00:00Z"
    }
  ]
}
```

### `exchange.capability`

```json
{
  "observations": [
    {
      "dimension": "operate",
      "phase": "before",
      "finding": "Training required",
      "uncertainty": "Not yet measured",
      "evidence": []
    }
  ]
}
```

### `explorer.metadata-search`

```json
{
  "provider": "crossref",
  "query": "reproducible research",
  "limit": 10,
  "public_query_confirmed": false
}
```

### `data.csv-export`

```json
{
  "columns": [
    "x",
    "y"
  ],
  "rows": [
    [
      1,
      2
    ],
    [
      2,
      4
    ],
    [
      3,
      6
    ]
  ]
}
```

### `data.notebook-export`

```json
{
  "title": "Descriptive statistics",
  "description": "Check recorded inputs before executing the notebook.",
  "values": [
    1,
    2,
    3
  ]
}
```

### `engineering.openscad-export`

```json
{
  "shape": "box",
  "dimensions_mm": [
    10,
    20,
    30
  ]
}
```

### `research.bibtex-export`

```json
{
  "records": [
    {
      "title": "Example user-entered reference",
      "authors": [
        "A. Example"
      ],
      "year": 2024
    }
  ]
}
```

### `data.pipeline`

```json
{
  "steps": [
    {
      "id": "fit",
      "tool": "data.regression",
      "input": {
        "x": [
          1,
          2,
          3,
          4
        ],
        "y": [
          2,
          4,
          5,
          8
        ]
      }
    },
    {
      "id": "compare",
      "tool": "validation.compare",
      "input": {
        "expected": [
          2,
          4,
          5,
          8
        ],
        "observed": {
          "$step": "fit",
          "path": [
            "predictions"
          ]
        },
        "absolute_tolerance": 1
      }
    }
  ]
}
```

## Export formats

CSV, Jupyter Notebook (`.ipynb`), OpenSCAD (`.scad`) and BibTeX are generated. Jupyter and OpenSCAD themselves are not deployed or executed by this release.

See [API Reference](API-Reference) and [Artifacts and Reproducibility](Artifacts-and-Reproducibility).
