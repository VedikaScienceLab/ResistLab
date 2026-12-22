# ResistLab

### Investigating Antibiotic Resistance Through Computational Modelling

**Version 1.0 | December 2026**

A student-led computational research project combining biology, mathematics and computer science to explore antibiotic resistance using Python simulations.

## Project Overview

Antibiotic resistance is a growing global health concern. ResistLab was developed to explore how resistant and susceptible bacterial populations change under different conditions.

The project combines six computational experiments with an interactive simulator that allows users to investigate bacterial population growth and antibiotic resistance.

## Personal Motivation

My interest in this topic began while studying biology. I wanted to explore how antibiotic resistance develops and whether computer simulations could help explain this scientific problem.

## Research Question

How does changing the antibiotic kill rate affect bacterial population growth and the proportion of resistant bacteria over repeated simulation cycles?

## Hypothesis

Increasing the antibiotic kill rate will reduce the number of susceptible bacteria but increase the proportion of resistant bacteria in the surviving population.

## Research Methodology

The project was developed gradually, beginning with simple calculations and progressing towards a more realistic mathematical model.

The investigation explored:

- Bacterial survival after antibiotic exposure
- Different antibiotic kill rates
- Different starting percentages of resistant bacteria
- Repeated cycles of antibiotic exposure and bacterial growth
- A control experiment without antibiotics
- The effect of limited resources on bacterial population growth

## Final Simulation Model

The final model uses the following starting conditions:

- Initial bacterial population: 1,000
- Maximum population capacity: 5,000
- Adjustable initial resistance percentage
- Adjustable antibiotic kill rate
- Adjustable number of simulation cycles

The simulator displays bacterial population changes through graphs and numerical results.

## Key Findings

The final simulator was tested using an initial resistance of 5% over five simulation cycles.

| Antibiotic Kill Rate | Final Population | Resistant Bacteria | Resistance |
|---|---:|---:|---:|
| 0% | 4,996 | 251 | 5.02% |
| 50% | 1,793 | 1,127 | 62.86% |
| 90% | 1,367 | 1,367 | 100% |
<img width="1305" height="815" alt="IMG_6197" src="https://github.com/user-attachments/assets/8f02cc3c-6b7a-4e32-a886-c872e447450c" />

Within the model, increasing the antibiotic kill rate reduced the total bacterial population across the tested conditions but increased the proportion of resistant bacteria.

These findings demonstrate the principle of natural selection under the assumptions of the simulation.

## Explore the Research Project

[View the complete ResistLab research notebook](ResistLab_V1.ipynb)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VedikaScienceLab/ResistLab/blob/main/ResistLab_V1.ipynb)

The notebook contains the scientific background, Python code, experiments, graphs, results and conclusions.

## How to Use the Simulator

Open the notebook in Google Colab and select Runtime > Run all.

Adjust the three interactive controls:

- Initial resistance percentage
- Antibiotic kill rate
- Number of simulation cycles

Observe how the bacterial populations and resistance percentage change.

## Tools and Technologies

- Python
- Google Colab
- Matplotlib
- Pandas
- IPywidgets
- Mathematical modelling
- Data visualisation

## Limitations

ResistLab is a simplified computational model.

It does not account for every biological factor involved in antibiotic resistance, such as genetic mutations, different bacterial species, different antibiotics or the human immune system.

The results are generated through simulations rather than laboratory experiments.

## Future Improvements

- Develop a standalone interactive web application
- Introduce bacterial mutations
- Explore different bacterial growth rates
- Investigate additional antibiotic exposure patterns
- Compare simulation results with published scientific data

## Scientific References

- [World Health Organization - Antimicrobial Resistance](https://www.who.int/news-room/fact-sheets/detail/antimicrobial-resistance)
- [CDC - About Antimicrobial Resistance](https://www.cdc.gov/antimicrobial-resistance/about/)
- [OpenStax - Population Growth and Regulation](https://openstax.org/books/concepts-biology/pages/19-2-population-growth-and-regulation)

## Project Status

Version 1.0 - Initial computational research model completed.

Further development and testing are planned.

---

ResistLab | VedikaScienceLab

Biology × Mathematics × Computer Science

For educational and research purposes only. Not intended for medical use.
