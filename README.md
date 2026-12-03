# Travel Agency Customer Segmentation

**DS223 · Group 3**

This case study uses hotel search and booking records to group travelers' home cities by their typical travel behavior. The analysis compares K-means models, describes the selected segments, and proposes one campaign test for each.

## Results

The model covers 802 home cities and 62.27% of the cleaned records. Each modeled city had at least 20 usable records.

| Segment | Cities | Proposed campaign test |
| --- | ---: | --- |
| Short-stay small parties | 342 | Promote two- to three-night hotel offers with a quick path to book one room. |
| Advance package planners | 220 | Promote packages earlier in the planning window. |
| Larger-party travelers | 240 | Surface family rooms and multi-room availability. |

Two clusters scored higher on statistical separation. The three-cluster solution gives the agency a distinct campaign to test for larger parties. The notebook discusses the overlap between segments and how to measure campaign performance.

## Files

- [Travel Agency.ipynb](Travel%20Agency.ipynb) contains the analysis, saved results, and charts.
- [data/travel.csv](data/travel.csv) contains the source records.
- [docs/features.png](docs/features.png) describes the source columns.
- [requirements.txt](requirements.txt) lists the Python packages used to reproduce the results.

## Reproduce the results

Run these commands from the repository directory with Python 3.12:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace "Travel Agency.ipynb"
```

For interactive use, run `python -m jupyter lab` in the activated environment, open the notebook, and choose **Run All Cells**.

Assignment materials are from the [DS223 starter repository](https://github.com/hovhannisyan91/Customer_Segmentation).
