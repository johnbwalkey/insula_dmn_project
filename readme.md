# Insula and Default Mode Network Functional Connectivity

### Interoception, Exteroception and Anxiety

**John Walkey, BA, BEd, MSc (Neuroscience)**  
Lethbridge, Alberta, Canada

## Overview

This project explores functional connectivity between the
insula and the default mode network (DMN) using functional
magnetic resonance imaging (fMRI).

The broader research interest concerns how the brain integrates
information originating within the body (interoception) and
information originating in the external environment
(exteroception), and how these processes relate to anxiety,
attention and emotional regulation.

## Research Questions

- How does functional connectivity between the anterior insula
  and the default mode network vary across individuals?

- Is trait anxiety associated with differences in functional
  connectivity between these regions?

- Do individual differences in interoceptive attention relate
  to interactions among large-scale brain networks?

- Could altered network switching contribute to the persistence
  of anxiety and internally directed attention?

## Working Hypothesis

Anxiety may be associated with an increased allocation of
attention toward internal bodily signals and perceived threats.

Individual differences in the processing of these signals
may be reflected in patterns of functional connectivity among
the salience, default mode and central executive networks.

Of particular interest is whether altered coordination among
these networks contributes to difficulty disengaging from
internally generated concerns and redirecting attention toward
external, goal-directed activities.

These hypotheses remain subject to empirical investigation.

## Theoretical Framework

The project draws upon the triple network model of
psychopathology and research into interoceptive processing.

| Network | Regions of Interest | Functions of Interest |
|---------|---------------------|-----------------------|
| Default Mode Network (DMN) | Medial prefrontal cortex, posterior cingulate cortex | Self-referential processing and internally directed cognition |
| Salience Network (SN) | Anterior insula, dorsal anterior cingulate cortex | Salience detection, interoception and network coordination |
| Central Executive Network (CEN) | Dorsolateral prefrontal cortex, posterior parietal cortex | Executive control and goal-directed behaviour |

## Methodological Approach

The project explores computational methods for:

1. Loading and visualizing functional MRI data.
2. Anatomical and functional brain parcellation.
3. Defining regions of interest (ROIs).
4. Extracting regional BOLD time series.
5. Constructing functional connectivity matrices.
6. Examining connectivity between the insula and DMN regions.
7. Exploring relationships between connectivity and behavioural
   measures.
8. Visualizing and interpreting functional brain networks.

## Software and Tools

- Python
- Jupyter Notebook
- Nilearn
- NiBabel
- NumPy
- Pandas
- SciPy
- Matplotlib
- NetworkX

## Repository Structure

| Directory | Contents |
|-----------|----------|
| data/raw | Input data and behavioural measures |
| fmri_learning | Introductory fMRI analysis workflows |
| notebooks | Pilot analyses, computational experiments and visualizations |
| requirements.txt | Python software dependencies |

## Current Status

This repository contains exploratory analyses, pilot notebooks
and computational learning exercises using publicly available
fMRI data.

The current emphasis is on developing and understanding
functional connectivity analysis methods and establishing
reproducible computational workflows.

Functional connectivity describes statistical relationships
between brain signals. Establishing causal mechanisms or
network switching dynamics requires additional analyses and
appropriate experimental designs.

## Future Directions

- Investigation of anterior insula connectivity with individual
  DMN regions.
- Comparison of state and trait anxiety.
- Investigation of interoceptive and exteroceptive attention.
- Dynamic functional connectivity analysis.
- Examination of salience network involvement in network switching.
- Integration of physiological, behavioural and neuroimaging data.
- Application of connectome-based predictive modelling.

## Selected References

- Menon, V., & Uddin, L. Q. (2010). Saliency, switching,
  attention and control: A network model of insula function.
  [Brain Structure and Function](https://doi.org/10.1007/s00429-010-0262-0)

- Menon, V. (2011). Large-scale brain networks and
  psychopathology: A unifying triple network model.
  [Trends in Cognitive Sciences](https://doi.org/10.1016/j.tics.2011.08.003)

- Craig, A. D. (2009). How do you feel — now? The anterior
  insula and human awareness.
  [Nature Reviews Neuroscience](https://doi.org/10.1038/nrn2555)

- Paulus, M. P., & Stein, M. B. (2006). An insular view
  of anxiety.
  [Biological Psychiatry](https://doi.org/10.1016/j.biopsych.2006.03.042)

## Related Projects

- [Connectome-Based Predictive Modelling](https://github.com/johnbwalkey/connectome-cpm)
- [Computational Neuroscience and Research Methods](https://github.com/johnbwalkey/PhD)

## Author

John Walkey  
MSc Neuroscience, University of Lethbridge

[www.walkey.ca](https://www.walkey.ca)
