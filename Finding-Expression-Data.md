## Objective 
Find how to get an RNA Expression Dataset for Assignment 1.

## Duration
Time estimated: 2 hours \
Time Taken: 2 hours

## Notes
Bulk RNA seq expression we want to do \
What is MicroArray Expression - What is it - Probe has to be on MicroArray - To measure expression \
Which probe in which well?

RNA Seq - NO chip needed - count is a direct measure of expression - but the longer the gene the more bias so normalization effects will be done. \

Need to have enough samples, absolute minimum are 6 samples. \

Important to note which reference genome is given \

HTSeq is popular and gives raw counts \

Normalisation post generation of raw data \

edgeR is a good tool for modelling \

Pipeline \
Align -> Assemble -> Quantify -> Normalize -> Model

### Finding the Expression Dataset
Used the code given in lecture with slight modifications to get the dataset. \
Modifications in the SQL query. \
Two Potential datasets \
GSE136961 \
GSE159787