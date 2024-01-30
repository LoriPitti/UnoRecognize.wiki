# UNO RECOGNIZER
## This program take in input an image from _dataset/scene/(testing or training)_ and: 

       1. localize the cards
       2. classify the card color
       3. classify the card symbol

Group of cards and  unknown object are recognized too.

# TO START: 
*  select the file from _training_ or _testing_ directory and execute _starter.mat_
 * _analyze_results.m_ must be started only to generate confcharts of all the 30 images.


# main concepts
* segmentation is made with a combination of _binarization_ on _V (hsv)_, _CB(YcbCr)_ and _CR(YcbCr)_
* Colors are classified with a _knn classifier _
* Symbols are classified with a _template-matching_ algorithm
 