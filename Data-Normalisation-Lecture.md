## Objective
Learn what data normalization is and why it's important. Learn to conduct data normalization in R.

## Duration 
Time estimated: 1 hour

Time Taken: 1.5 hour

## Notes

We expect our data to be the same for a certain gene from a certain sample every time.

However in reality this is not the case. 

Think of a shooting range example, we expect our data to be bullseye. 

However sometimes the bullseye can be missed. 

This is due to the fact that there is human error while doing analysis, different people might conduct it slightly differently. 

Sometimes "same" reagents in different bottles may result in difference in results.

When conducting analysis we are interested in biological variation. 

If we do not normalize our data, the differences we get may be due to technical variation which we are not interested in.

So we should correct for this technical variation.

### RNA Seq Expression
In lecture we discussed two examples of how signals generated from RNA seq experiments can give an analysis which may be false if we do not normalize the data. 

### Different types of Distributions for Data
- Normal
- Poisson
- Log 
- Bimodal 

## Methods for Normalisation 

TMM vs Relative Log Expression 

Tmm is sample based. 

RLE is gene based.
