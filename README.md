<h1 align="center">Gate Entry Set Analysis</h1>

<p align="center">
  A small Python project that studies ticket holders across three entry gates using set operations.
</p>

---

## About the Project

At a busy event, people don't always use only one gate. Some walk in through Gate A, others through Gate B, and a few appear at more than one. This project models that situation with Python sets and answers the questions an organiser would actually ask:

- How many unique people attended in total?
- Who used both Gate A and Gate B?
- Who used Gate A but never Gate B?
- Who used exactly one gate?
- What changes after a late entry and a removal?

It was built as practice for understanding how sets behave, and why they are a good fit when duplicates should not matter.

## Concepts Practised

| Concept | Where it is used |
|---|---|
| Union (`\|`) | Total unique people across all gates |
| Intersection (`&`) | People common to Gate A and Gate B |
| Difference (`-`) | Gate A visitors who never used Gate B |
| Combined differences | People who used exactly one gate |
| `add()` and `discard()` | Updating gate records |
| `sorted()` | Clean, predictable output |

## Sample Data

```python
gate_A = {101, 102, 103, 104, 105, 106}
gate_B = {104, 105, 107, 108, 109}
gate_C = {101, 107, 110, 111, 112}
```

## Sample Output

```
1. Total unique people: 12
2. Gate A and Gate B: [104, 105]
3. Gate A but not Gate B: [101, 102, 103, 106]
4. Exactly one gate: [102, 103, 106, 108, 109, 110, 111, 112]
5. Gate A: [101, 103, 104, 105, 106]
   Gate B: [104, 105, 107, 108, 109]
   Gate C: [101, 107, 110, 111, 112, 113]
6. Final unique ticket holders: 12
```

## A Note on "Exactly One Gate"

It is tempting to use symmetric difference (`^`) for this, but it keeps elements that appear in an odd number of sets, which includes someone present in all three gates. To stay correct for any data, this project removes the other two gates from each set and joins the results:

```python
exactly_one = (
    (gate_A - gate_B - gate_C)
    | (gate_B - gate_A - gate_C)
    | (gate_C - gate_A - gate_B)
)
```

## How to Run

```bash
git clone https://github.com/Rammal-Ahmed/gate-entry-set-analysis.git
cd gate-entry-set-analysis
python main.py
```

Python 3.8 or newer is recommended. No external libraries are needed.

## Project Structure

```
gate-entry-set-analysis/
├── main.py
└── README.md
```

## What I Learned

- Sets remove duplicates automatically, so the data stays clean.
- `discard()` is safer than `remove()` when an item may not exist.
- Symmetric difference and "exactly one" are not always the same thing.
- Sorting the output makes results easier to read and compare.

## About me

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)

<div align="center">

If you found this useful, consider giving it a star ⭐

**I truly value your feedback and welcome any suggestions for improvement**

**Always open to fresh perspectives, constructive feedback, and new ideas**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details

---

*Developed as part of my Python programming practice*

---

**Project Status:** Completed

</div>
