Grail Bio's cancer detection algorithm, commercially available as the Galleri test, utilizes targeted methylation sequencing of cell-free DNA (cfDNA) combined with advanced machine learning classifiers. Unlike traditional liquid biopsies that look for genetic mutations (which can be rare or shared by non-cancerous cells), Grail's algorithm analyzes specific methylation patterns—chemical modifications to the DNA that act as a stable "fingerprint" for gene expression. This approach allows the system to detect a shared cancer signal across more than 50 types of cancer and, uniquely, predict the specific Tissue of Origin (TOO) with high accuracy. 

***

The Biological Mechanism
 
Diagram showing the targeted methylation sequencing workflow and computational analysis


The core of the technology is the detection of abnormal methylation. In healthy cells, methylation (the addition of a methyl group to cytosine bases) regulates gene expression, typically silencing specific genes.
Cancer Signatures: Cancer cells exhibit distinct hypermethylation and hypomethylation patterns compared to healthy cells. These patterns are often shed into the bloodstream as cfDNA fragments.
Tissue Specificity: Because methylation controls cell identity (making a liver cell different from a lung cell), these patterns are inherently tissue-specific. This allows the algorithm to trace the signal back to the organ where the cancer originated.
 
Algorithmic Architecture
1. Targeted Methylation Sequencing
Instead of sequencing the entire genome, the assay targets approximately 100,000 specific genomic regions covering roughly 1 million CpG sites. These regions were identified through the CCGA study as being the most informative for distinguishing cancer from non-cancer.
2. Pattern Recognition Classifier
A machine learning classifier analyzes the sequencing data to identify specific methylation densities and patterns. It treats the observed fragments as a mixture of latent methylation patterns, assigning a probability score for the presence of a cancer signal.
3. Tissue of Origin (TOO) Prediction
If the classifier detects a cancer signal (binary classification), a secondary algorithm compares the observed methylation fingerprint against a reference atlas of tissue-specific signatures. This predicts the anatomical origin (e.g., pancreas, lung, ovary) to guide diagnostic follow-up. 
Validation & Performance Data
 
Training Foundation: The CCGA Study: The algorithm was trained and validated using data from the Circulating Cell-free Genome Atlas (CCGA) study, a massive prospective observational study involving approximately 15,000 participants (both with and without cancer). This vast dataset allowed the machine learning model to learn the subtle differences between healthy and cancerous methylation profiles.
Specificity: 99.5% (0.5% False Positive Rate)
TOO Accuracy: ~89-93% accuracy in predicting the correct organ when a signal is found.
Target: 50+ Cancer Types (including unscreened cancers like pancreatic and esophageal).