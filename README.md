# Which colleges beat their expected earnings?

**[Open the live site](https://ryanareid07-sys.github.io/college-scorecard/)**

> **Finding:** Out of 1,355 colleges, Babson, Bentley, and Harvey Mudd make the strongest case for added value. Their former students earn 36% to 66% more than expected, while the typical college with a similar focus lands right around expectations.

![Actual vs. expected earnings](figures/actual_vs_expected.png)

## Question
Given who a college admits and what its students study, what would we expect its graduates and other former students to earn? Which colleges land well above or below that?

## Approach
- **Data:** U.S. Department of Education [College Scorecard](https://collegescorecard.ed.gov/data/), most recent institution-level file. 1,355 colleges that mainly award bachelor's degrees and have at least 500 undergraduates.
- **Excluded:** 59 colleges where at least half of degrees are in health fields, because they aren't comparable to general colleges.
- **Outcome:** Median earnings 10 years after entry.
- **Models:** Linear regression and random forest, compared with a median baseline.
- **Validation:** 5-fold cross-validation, so every prediction is for a college the model never saw. Branch campuses that share one earnings figure are collapsed to the largest campus.

## Results
| Model | R² | Typical error (MAE) |
|---|---|---|
| Baseline (median) | -0.03 | $11,685 |
| Linear regression | 0.76 | $5,633 |
| Random forest | 0.74 | $5,933 |

Twelve colleges ranked in the top 50 under all five versions of the model. They fall into three groups:

- **Tech and business (Caltech, Harvey Mudd, Babson, Bentley):** The strongest case for added value. Babson, Bentley, and Harvey Mudd beat expectations by 36% to 66%, far more than colleges with a similar focus. Their graduates may be landing in higher-paying careers like finance and tech, but the schools could also be attracting more driven students. I leave Caltech out of the finding because it has no SAT score in the data.
- **Maritime (Cal Poly Maritime, SUNY Maritime):** Specialized training likely leads straight into well-paid jobs, and the model has no variable for it.
- **Mostly working adults (such as Excelsior and Charter Oak):** I expected older, more experienced students to explain these gaps. Adding average starting age to the model barely changed them, so the cause may be which adults enroll. The data can't show that.

## So what
For a high school senior who cares most about earnings:

- **Start with actual earnings, then use the gap to compare similar options.** Beating expectations isn't the same as earning a lot. Columbia Southern beats expectations by 56%, but its typical earnings are $66,855. The University of Virginia beats them by 23%, at $96,468.
- **Look at what goes with higher earnings.** Colleges with more engineering, business, and social science degrees tend to have higher earnings. These are patterns across colleges, not a promise for any one student.

![What goes with higher earnings](figures/drivers.png)

## Limitations
- Earnings cover only students who received federal financial aid.
- A gap is not proof that the college caused it. It also reflects anything the model leaves out.
- About a third of colleges don't report SAT scores. The model fills in the median, which can make selective schools without scores (such as Caltech) look like bigger over-performers than they are.
- Some specialized colleges remain, such as maritime academies. The model has no variable for their programs, so part of their gap likely reflects what they teach.
- About 30 colleges share one earnings figure across several campuses, while the expected figure uses only the largest campus. Embry-Riddle Worldwide is one, so its gap also reflects its traditional campuses.
- Region is only a rough control for local wages and cost of living.

## Website
`index.html` is a searchable version of these results. It's one file with the data built in, so you can open it directly in a browser.

## Run it
1. `pip install -r requirements.txt`
2. Run `analysis.ipynb` from top to bottom. The columns it needs are in `data/scorecard_subset.csv`. In Google Colab, upload that file when the button appears.

The subset comes from the Scorecard file available in October 2026. To use a newer release, download the full file from the link above and save its .csv under the same name. Results may differ slightly.

## Credit
This is an independent extension of a team project for SYS 2201 at the University of Virginia. Original team: Ryan Reid, Brendan Pope, Graham Fox, Matthew Kamon, Austin Clayton.
