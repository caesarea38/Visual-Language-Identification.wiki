In addition to training a deep neural network, we tried another approach to language identification. 
Here we use an existing OCR algorithm and then pass the recognized text into a language recognition software. 
This may sound contradictory at first, since we want to improve OCR algorithms with the help of language identification, as mentioned in our [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/blob/main/README.md), but as we will see, this approach achieved very good results on the IMPACT data. 
In contrast to the normal use of OCR algorithms, we do not need perfectly extracted text for language detection. 
For this approach, it is already sufficient if a larger part of the existing words is recognized correctly, because this should be enough for such software to derive the correct language.

As an example, the following, already known, OCR result can be considered:

![image](uploads/4c6a2f5af54c7cc53483341a019cd2b3/image.png)

Even if the used OCR algorithm was executed with the wrong source language, it should be clear that the language on the initial image is German.

We take advantage of this fact in this approach and thus try to improve OCR algorithms with the help of OCR algorithms.

Specifically, we use the OCR software Tesseract. 
This is one of the most accurate open-source OCR algorithms on the market, developed since 1980 and sponsored by Google as open-source software since 2006.
Today, Tesseract can identify far more than 100 languages and language variants. 
It also supports more than 30 different scripts, such as Latin, Chinese, or Cyrillic.

The concrete approach consists of the following steps:
1. Running Tesseract on the initial image
    - First, the Tesseract algorithm must be run several times on the source image. 
Optimally, once for each language present (in the source data). 
This means that in the case of the IMPACT data (Dutch, Slovenian, Spanish, Bulgarian, Polish, and Czech) the algorithm should be executed 6 times. 
However, Tesseract also makes it possible to analyze several languages simultaneously in one image. 
For this purpose, one can simply pass a concatenation of language codes to the algorithm. 
As a result, the algorithm for the IMPACT dataset only must be executed two times. 
Once with the input language `nld+slv+spa+pol+ces` and another time with the input language `bul`. 
Our analyses have shown that it is unavoidable to run the algorithm at least for each script (i.e., Latin and Cyrillic in this case). 
Running with the complete language string `nld+slv+spa+pol+ces+bul` on a Bulgarian image would only cause Tesseract to try to detect Latin letters and characters in the Cyrillic script. Continuing to work with the result of such an analysis would never lead to correct speech recognition.
    - Next, we compare the outputs of the different runs. 
To do this, we look at the confidences given by Tesseract with which the individual words were extracted. 
The assumption is that the run with the correct input script also has the highest confidence in character recognition. 
In the case of the IMPACT data, for an image with Bulgarian script, the Tesseract output with the input language `bul` should have a higher confidence than, for example, an analysis with the input language `nld+slv+spa+pol+ces+bul`. 
The output with the highest confidence is then subsequently used in the next step.
2. Running language recognition with "langdetect"
After the text has been extracted using Tesseract and the correct script as input, the final step is to determine the language. 
To do this, we pass the identified text to the language recognition software "langdetect" and receive the presumed language in the form of an ISO-639-1 code.

# Results
As mentioned earlier, this approach does yield good results in identifying languages. 
The chart below compares our tesseract approach with our fully-supervised trained ResNet-18 model based on the IMPACT data. 
We analyzed 500 images per language and compared the accuracy of the two approaches. 
As can be seen, the OCR method produces very good results for all languages and thus generally performs better than our trained ResNet. 
Additionally, it should be mentioned that these results were obtained without considering the existing language labels.
This has the advantage that the described OCR approach should achieve similarly good results on the unlabeled WPI data. 

<img src="uploads/7c1a17706e6c730e1f2eca8ccb7917d6/image.png"  width="650" height="400">


# Drawbacks
A significant disadvantage of this approach is the high amount of time required to perform a single analysis. 
This is due to the high overhead involved in running an OCR algorithm. 
Even a single execution of Tesseract causes this approach to take significantly more time than language identification with the help of a neural network. 
However, due to the presence of different scripts in the source data, this step must be applied several times. 
Furthermore, some Bulgarian images were divided into three columns with very small font. 
The analysis of such an image could take up to 45 seconds in that case. So, even though the presented method provides promising [results](#results), it is not suitable for the analysis of several several hundred thousand images due to the high run time

# Outlook
The execution of Tesseract took a particularly long time when a lot of text was present on the input images. 
This is not surprising, since in this case more analysis and extraction effort is obviously required. 
However, for the intended goal, it is not necessary to extract the entire text of an image. 
As already explained, the advantage is that even a few correctly identified words can lead to the recognition of the correct language. 
For this reason, it should be sufficient if in a preprocessing step a few sentences or even single words are selected for further analysis. 
If Tesseract is then executed, this should lead to a significant improvement in runtime.

Since the focus in this project was on the development of a deep learning model, this approach was not investigated in more depth and optimized.
