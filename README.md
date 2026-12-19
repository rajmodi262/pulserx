# PulseRx

Which doctors should a medicine sales team visit, and how often? A practice project in SQL, Python, Alteryx and Tableau.

![PulseRx web dashboard on invented data](docs/images/dashboard.png)

**All data is invented.** [`data/generate_data.py`](data/generate_data.py) creates the brands, doctors, sales people and visits. For the same question on real data, see [PharmaTarget](https://github.com/rajmodi262/pharmatarget).

## What it does

- Puts doctors into ten groups by how much they prescribe.
- Plans how many visits each group should get.
- Checks whether the team has enough time for that plan.
- Shows where today's visits go instead.

## What is finished

| Part | State |
|---|---|
| Python and SQL | Work, and tests check that both give the same rows |
| Web dashboard | Works |
| Alteryx workflow | Written by hand, **not yet opened in Alteryx** |
| Tableau file | Two sheets, **no dashboard yet** |

## Run it

```bash
git clone https://github.com/rajmodi262/pulserx.git
cd pulserx
pip install -r requirements.txt
python alteryx/run_pipeline.py
python -m pytest
```

## Limits

- The waste it finds was planted in the data, so finding it proves only that the method works.
- Groups use volume only. A doctor who already prescribes one brand most of the time has little left to win.
- The data cannot show whether a visit changes anything.

Results and assumptions: [full description](docs/FULL_README.md). Licence: [MIT](LICENSE)
