# UNO RECOGNIZER
## This program take in input an image from _dataset/scene/(testing or training)_ and: 

       1. localize the cards
       2. classify the card color
       3. classify the card symbol

Group of cards and  unknown object are recognized too.

# To Start: 
*  select the file from _training_ or _testing_ directory and execute _starter.mat_
 * _analyze_results.m_ must be started only to generate confcharts of all the 30 images.


# main concepts
* segmentation is made with a combination of _binarization_ on _V (hsv)_, _CB(YcbCr)_ and _CR(YcbCr)_
* Colors are classified with a _knn classifier_
* Symbols are classified with a _template-matching_ algorithm
 
# Accuracy and limitations
* is assumed that a card in a group of cards can be rocognized only if the _center oval_ and _top-left corner_ are visible. 
* is assumed that the _back cards_ are recognized only if the reflection on it is not homogeneous
* The accuracy of the _color claffier_ depends on the variance of the hue of the dataset pixels _(dataset/colors)_
* The accuracy of the _symbol classifier_ depends on the quality and sharpness of the template imgs   _(dataset/templates)_
