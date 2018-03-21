# **Welcome to the peptide-serum-stability wiki!**
# Introduction
peptide-serum-stability assists in the analysis of peptide fragments in peptide serum stability studies.

Serum stability studies assess the ability of a peptide to resist degradation by serum proteases. During the study, the peptide is incubated in serum and then aliquots are taken from the serum periodically. These aliquots are analyzed using mass spectrometry (such as MALDI-ToF) and measurements from the mass spectrometry is produced.

Instead of manually calculating molecular weights of peptide fragments and matching to the mass spectrometry measurements, peptide-serum-stability performs this process programatically. The program generates all possible peptide fragments with the given peptide sequence, and then calculates the fragments' theoretical molecular weights. Then, for every mass spectrometry measurement, the program will suggest possible fragments that match up to this data input.

The current implementation of peptide-serum-stability can analyze linear and certain types of cyclic peptides. The cyclic peptides that can be analyzed are amide, disulfide and DFBP.

# Table of Contents
## 1. [Start-up / Installation Guide](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Start-up---Installation-Guide)
## 2. [Sample Run: Interactive Mode](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Sample-Run:-Interactive-Mode)
### - [Linux](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Sample-Run:-Interactive-Mode#linux)
### - [Windows](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Sample-Run:-Interactive-Mode#windows)
### - [Mac](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Sample-Run:-Interactive-Mode#mac)
## 3. [Interpretation of Program Output](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Interpretation-of-Program-Output)
## 4. [Input Mode](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Input-Mode)
## 5. Description of Algorithm
## 6. Possible Future Directions
