# Grokking in Mean Field Tutorial · Dec 2026

An interactive tutorial on delayed generalization in neural networks. It starts with a pixel classifier, builds up to the mean-field view of training, and uses modular addition to show how learning curves and Fourier features can tell different parts of the same story.

[Open the tutorial on GitHub Pages](https://michellejdong.github.io/grokking-mean-field-tutorial/)

## Open the tutorial

Download the repository using **Code → Download ZIP**, extract it, and open `grokking-mean-field-tutorial.html` in a browser. You can also clone the repository and open the same file. Keep all six HTML files in one folder so the navigation tabs can find the other pages. The animations, labs, plots, and tables run locally in the browser. Links to papers and source data open online.

| Page | What you’ll find |
| --- | --- |
| [Outline](outline.html) | The research question, the experiment procedure, a short animated overview, and examples of other tasks researchers have used to study grokking. |
| [Content](grokking-mean-field-tutorial.html) | The main lesson, with worked pixel and digit examples, equations and definitions, a particle cloud, the Fourier explanation, and a walkthrough of fine-tuning spillover. |
| [Results](results.html) | Recorded run histories and parameter grids. Browse phase diagrams, compare model depths and clock sizes, inspect Fourier concentration, and explore Transformer and spillover experiments. |
| [Important Notes](important-notes.html) | An interactive [guide to 18 quantities](important-notes.html#bigger-or-smaller) explains when to aim higher, lower, or near a reference value. Try the stability rule, watch a step overshoot and retry, and compare clock sizes at a matched cutoff. |
| [Future Directions](future-directions.html) | Eight concrete cases for why grokking matters to AI safety, ten directions at the research frontier, ten proposed experiments, and ten mathematical and physical directions. |
| [Slides](slides.html) | A 30-minute presentation of the experiments, with interactive figures, definitions, speaker notes, and an optional appendix. |

## Present the tutorial

Open [Slides on the personal site](https://michellejdong.github.io/grokking-mean-field-tutorial/slides/) or open `slides.html` offline. Choose the slides for your talk, switch between light and dark backgrounds, and edit the text and speaker notes on the page. Your choices are saved in the current browser. Download an edited HTML copy to present it on another computer. The figures, run data, and mathematical fonts travel with the file. In **Edit**, write inline equations inside `\( … \)` and display equations inside `\[ … \]`. The presentation typesets both offline.

The main talk contains 45 slides and totals 30 minutes. The [annotated bibliography](https://michellejdong.github.io/grokking-mean-field-tutorial/slides/#sources) has 19 clickable primary sources across 10 additional slides. Each citation explains the published finding and its use in the talk. Eight optional appendix slides include the independent [attention-head weight-decay replay](https://michellejdong.github.io/grokking-mean-field-tutorial/slides/#attention-decay-pair).

On [the input slide](slides.html#clock-split), choose two clock numbers to see their one-hot vectors and the correct sum. Each input has one active position. On [the richness slide](slides.html#richness-regimes), compare the fitted curve and the movement of individual neurons as you change γ. Both networks start with the same neurons and fit the same target.

The opening slides introduce grokking and mean-field learning through the clock task and particle motion. In [one recorded run](slides.html#grokking-trace), choose the model settings and switch among training and held-out accuracy, their gap, or Fourier concentration. The [clock comparison](slides.html#neighboring-clocks) overlays individual moduli at a common richness and training fraction. Choose **53–62** for the ten neighboring clocks. At 40% training and seed 0, seven of those ten reached 90% held-out at γ = 5 and nine reached it at γ = 10. The cutoff can be set in function time or accepted updates, and the data table lists the checkpoint used for each curve.

Open the [phase-sweep table](https://michellejdong.github.io/grokking-mean-field-tutorial/slides/#phase-sweep-table) to search or sort all 252 settings, export rows, and inspect the saved checkpoints for a run. Compare two trajectories at the same function time or accepted-update count. In the [toy-to-Qwen comparison](https://michellejdong.github.io/grokking-mean-field-tutorial/slides/#toy-to-qwen-table), the four conclusions link to the full topic measurements, kernel predictions, and replay tables. Choose **Full data table** beside a result figure to inspect its underlying values.

On the [training-cost slide](slides.html#training-cost), the 0.1–100 range contains 17 recorded richness settings, including six that stayed below 90% held-out through their last observation. At γ = 50 the model reached 90% in 402 accepted updates. Switch to all settings to inspect 29 richness values on the same 50% split. In the [depth comparison](slides.html#depth-main), switch from the 0–100% accuracy scale to a 0–5% view of the three- and four-layer curves. The 1/59 uniform-guess line marks 1.69%.

## What the experiments ask

- **When does generalization come late?** The main sweep learns `(a + b) mod 59` from a subset of the ordered pairs. The mod 5 lab uses a smaller clock so you can follow the arithmetic by hand. Varying the training fraction and richness lets us compare how quickly training and held-out accuracy rise.
- **What changes inside the model?** The Fourier panels relate held-out accuracy to the concentration of learned features in frequency space. The inverse participation ratio (IPR) summarizes that concentration. The Fourier and accuracy views can show different measurements from the same run.
- **What happens when we change the setup?** The clock comparisons include primes and composites, with larger neighboring pairs 59/60, 61/62, 71/72, and 83/84 at richness γ = 1.25 and 4. The depth comparison shows training and held-out curves for two, three, and four learned layers, with a shared time window and an Accuracy/Loss control. It includes 80% and 90% training at richness γ = 0.75, 2, and 5. Transformer panels also show runs that improved substantially and plateaued below the main accuracy target.
- **How far does fine-tuning reach?** The spillover experiment changes one topic and measures how the other topics move. The lesson pairs that setup with a chat-style example, a frozen-kernel prediction, and a leakage map.

The [higher-richness comparison](results.html#wide-richness-comparison) lets you pick a training fraction, choose curves, switch among training accuracy, held-out accuracy, and Fourier IPR, and inspect the last saved checkpoint at a shared cutoff. The main accuracy and Fourier grids show completed original observation windows for all 70 higher-richness settings. The 75 phase records include those 70 originals, three finished continuations and two interim continuations. The [longer-window comparison](results.html#wide-richness-extended-windows) shows the original windows alongside later checkpoints. The [training-cost comparison](results.html#wide-richness-cost) shows both function time and accepted updates to 90% held-out accuracy. The [richness lesson](grokking-mean-field-tutorial.html#richness-limit) gives a worked example of how a large update can overshoot.

The [richness study at 50% training](results.html#extreme-richness-pilot) compares 13 completed settings from γ = 100 to γ = 10,000,000,000 on the same modulo-59 split, alongside the wide-sweep references at γ = 0.1, γ = 1, and γ = 10. All 13 finished at 100% held-out. The highest richness first crossed 90% at τ ≈ 5.399e-9 after 13,082 accepted updates, then finished at τ ≈ 1.620e-8 after 519,740 accepted updates. [Run histories and verification](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs/tree/a8ef3b90caec3e0aec585a9f82c2cde97b51cb18/results/mod59-extreme-richness)

Choose function time or accepted updates on the horizontal axis. Checkpoint bars match the curve colors. The results table shows the updates to 90% training and held-out accuracy, the final function time, the total accepted and rejected updates, and the shared 1,279-update cutoff. The [70% training curves](results.html#wide-richness-cost) and [longer-window curves](results.html#wide-richness-extended-windows) also have adjustable cutoffs.

Both [γ = 10 continuations](results.html#wide-richness-extended-windows) reached τ = 50,000 with 100% training accuracy. At 30% training, held-out accuracy finished at 1.60% after 1,045,109 accepted updates. At 35% training, it finished at 23.33% after 1,202,488 accepted updates. Results shows each original τ = 10,000 history alongside its continuation.

The [held-out pair comparison](results.html#held-out-sums) follows γ = 10 and γ = 20 on the same 2,437 reserved modulo-59 inputs. At τ = 50,000, both solved 23 pairs, γ = 10 alone solved 16, and γ = 20 alone solved 79. Both missed the other 2,319. Each model solved exactly the same set at τ = 10,000 and τ = 50,000. Some incorrect predicted sums changed between those endpoints. At τ = 50,000, γ = 20 had used 1,927,784 accepted updates. [Predictions for every pair](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs/blob/7870d60e8991ff043cfbc5ef66f3d5a287267469/results/high-richness-wide-sweep/pair-predictions.csv)

The [four-setting comparison](results.html#held-out-sums-four) fixes the observation at τ = 10,000 and compares every pair of richness settings among γ = 10, 20, 50, and 100 on the same 2,437 held-out inputs. The γ = 50 and γ = 100 runs both solved 1,014 pairs. Another 200 were correct only at γ = 50, and 607 were correct only at γ = 100. Both missed the remaining 616. The γ = 100 run ended its original window after 2,491,782 accepted updates at 100% training and 66.52% held-out accuracy (1,621 correct), with a held-out peak of 71.89%. The first separate continuation checkpoint was at τ ≈ 10,130.26, with the same held-out accuracy.

Another 30%-training run, at γ = 50, ended its original τ = 10,000 window at 49.82% held-out accuracy. After resuming from those weights, the first new saved checkpoint reached 100% held-out at τ ≈ 10,315 and 1,073,040 total accepted updates. The latest interim continuation still has 100% held-out accuracy at τ ≈ 27,885.94. Results shows both windows. [Run histories and verification](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs/tree/7870d60e8991ff043cfbc5ef66f3d5a287267469/results/high-richness-wide-sweep)

The [47/48 and 53/54 comparisons](https://michellejdong.github.io/grokking-mean-field-tutorial/results/?clock-pairs=mid#modulus-neighbors) include richness γ = 5 and 10 alongside 1.25 and 4. Choose a richness and a shared observation window to compare the measured curves for each pair.

The [clock follow-ups](results.html#clock-followups) extend the 71/72 experiment to function time 20,000 and compare the odd prime 73 with the odd composite 75. View held-out accuracy and score loss within each shared observation window or across each run’s full saved history.

The [clock-size phase diagram](results.html?clock-range=all#modulus-results) opens with prime and composite sizes visible. A dash marks a setting with no saved run. The [complete clock table](results.html#modulus-table) opens with every saved richness and seed for the selected clock range and lists the factor pairs for each size. The [all-clock overlay](results.html#clock-overlay) lets you choose clocks and compare peak held-out accuracy and first crossing time at the same richness, cutoff, and target. The [matched richness plots](results.html#clock-richness-comparison) compare richness settings within clocks 10 and 54.

The modulo-10 stress run at γ = 1,000 is **interim**. At τ ≈ 5,671.33, after 121,684,000 accepted updates, its latest held-out accuracy was 0% and its post-fit peak was 3.33%. The matched modulo-54 run reached 90% held-out at τ ≈ 0.0958 and finished at 100%. [Stress-test report](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs/blob/ab8ec31b0f351d3022224865f273f0e48720ded4/results/modulus-comparison/very-high-richness/REPORT.md)

The [matched clock sweep](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs/blob/cae2e18509824fff3e6490274c4da0ee129a379b/results/modulus-comparison/high-richness-coverage/REPORT.md) covers all 41 measured clock sizes at γ = 5 and γ = 10. By τ = 10,000, 13 clocks reached 90% held-out accuracy at γ = 5 and 15 reached it at γ = 10.

The [spillover explorer](results.html#spillover) includes a color key for topics and line styles for matched seeds. Use its checkboxes to isolate a curve or compare several. The [topic separation lesson](grokking-mean-field-tutorial.html#spillover-topic-distance) explains the distance with examples about movies, pets, sports, and music.

The [expanded two-layer separation sweep](results.html?group=separation-spill#spillover) includes verified measurements at r = 5, 7, and 8. The grid shows the number of saved runs for each setting and links to the experiment manifest.

The [longer depth comparison](https://michellejdong.github.io/grokking-mean-field-tutorial/results/?depth-window=long#depth-pilot-results) follows two-, three-, and four-layer networks at 90% training and γ = 5. The original comparison is still available in the same selector.

The [Transformer lesson](grokking-mean-field-tutorial.html#transformer-lesson) animates weight shrinkage. [Transformer weight-decay results](results.html#transformer-weight-decay-grokking) compare recorded runs with and without decay, including the training fractions, richness settings, checkpoint times, and fresh replays. The [small language model lesson](grokking-mean-field-tutorial.html#small-language-model) follows the capital-city fine-tune step by step. [Qwen results](results.html#replay-review) compare measured and frozen-kernel leakage for all ten evaluation topics and show the independent replay.

## Read the new comparisons

The [mean-field comparison](grokking-mean-field-tutorial.html#mean-field-theories) explains why the project uses the two-layer particle model. Follow [the code and equations](grokking-mean-field-tutorial.html#mean-field-code), [the richness animation](grokking-mean-field-tutorial.html#richness-motion), and the [Wasserstein density and flux explorer](grokking-mean-field-tutorial.html#wasserstein-flow). [Gradient-flow Results](results.html#gradient-flow) show the 240-neuron direction run and all 14 numerical replays across widths from 64 to 4,096.

The [accuracy phase grid](results.html#grokking) shades successful runs by the first crossing in function time or accepted updates. The [power-law explorer](results.html#waiting) uses the same modulo-59 checkpoints, and the [Fourier timeline](results.html#grokking-anatomy) puts both accuracies and IPR on one chart. The [Transformer overlay](results.html#transformer-decay-overlay) and [leakage comparison](results.html#spillover-kernel-comparison) let you switch among recorded run groups. [From the toy model to an LLM](grokking-mean-field-tutorial.html#toy-to-llm) traces the spillover readout from synthetic topics to the Qwen adapter.

## How to read the plots

Training accuracy measures the pairs used for updates. Held-out accuracy measures the reserved pairs. To identify delayed generalization, look for a period when training accuracy is already high and held-out accuracy is still low, followed by a sustained held-out rise. The Results controls use thresholds such as 90% to make runs comparable. The checkpoint times, observation cutoff, and recorded curves provide the context for each threshold crossing. A low or plateaued curve describes the saved training window.

In the Results tables, accuracy bars fill at 100%. Blue time bars use a logarithmic scale with a labeled maximum per table. An amber bar marks a negative value. The number in each cell gives the displayed measurement.

Plots that have saved update counts offer separate function-time and accepted-update cutoffs. The checkpoint tables show both coordinates for the selected checkpoint. Click **Complete clock run table** to fold or reopen it. [Important Notes](important-notes.html) gives the formulas and a visual explanation of the trainer’s rule.

On **Results**, start with the [modulo-59 sweep](results.html#grokking), then open [model depth](results.html#depth-pilot-results), [clock sizes](results.html#modulus-results), [neighboring primes and composites](results.html#modulus-neighbors), [Transformer curves](results.html#transformer-semi-graphs), or [fine-tuning spillover](results.html#spillover). On each chart, check the selected training fraction, richness, metric, and cutoff before comparing results. Teaching examples and recorded experiments have separate labels throughout the tutorial.

## Experiment history and tutorial updates

The [experiment repository](https://github.com/michellejdong/from-mean-field-neural-networks-to-LLMs) holds the experiment code, recorded run histories, and reports. Results pages link to the relevant source revisions where available. For each verified release, load the new runs into the matching collections. The completed wide sweep uses the fixed modulo-59 protocol. The other clock sizes appear in the clock-size phase diagram, complete table, and overlay. Replace the six HTML files together in this repository and on the tutorial site to keep the summaries and plots aligned.
