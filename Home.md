# Welcome to the google-earth-flyto-quiz wiki

Embedded in the code you'll find lot's of very detailed instructions (in comments). But here's some general information.

***********************************************
### Contents:
1. What you should at least know about the code
2. Some tips & tricks

***********************************************

### 1. What you should at least know about the code

I tried to set the KML file up in a way non-programmers can just 'replace' and 'fill in'. If you leave everything between < > that you don't understand alone you'll be fine! For instance: `<br>, <p> en <font color="#111111">` at the beginning of lines take care of a tidy layout.

Below you can change the texts of our example questions, answers or paragraphs. Or change the link to your own (small) images. 
 
This quiz implements KML 2.2. Google extensions "flyto" and "balloon" (in descriptions of placemarks and folders. 
- incorrect answers are processed by `<a href="#FolderID;balloon">` (note: not to a Placemark and without flyto).
- correct answers are processed by `<a href="#FolderID;balloon">` (The balloon holds the flyto link to the next question-placemark).
You best note the GPS-coördinates upfront. They can be found under the viewer in (the real) Google Earth. Don't forget to adjust the Settings in GE to the decimal coörds format (via the top menu). 
 
Template of linktarget ID's:
a) 'true-or-false'-questions:
   - wrong answer a to question 1: linktarget `#q1aF;balloon` means 'question1-answer False' 
    (opens the 'try again'-balloon, no flyto)
   - wrong answer b to question 1: linktarget `#q1aF;balloon` (opens the same 'try again'-balloon)
	(correct) answer (c) to question 1: linktarget `#q1aT;balloon` (opens ballooon with flyto link, to placemark with the next question)
 	etc., etc.
b) multiple-choice questions: q1aa means 'question1-answer a' (b,c,d, etc.)
   Astound us!

You'll find more detailed instructions below (between html-comment brackets). You can just leave them because they are invisible. 

Last but not least: saving your file with the extension .kml will make it readable for Google Earth . . .
 


### 2. Some tips & tricks

The correct answer needn't always be the second option. If you firts note down the number of the correct answers below you can easily adjust the code so that won't be the case.

question 1: GPS-coördinates (............. , ................); correct answer: .....
question 2: GPS-coördinates (............. , ................); correct answer: .....
question 3: GPS-coördinates (............. , ................); correct answer: .....
question 4: GPS-coördinates (............. , ................); correct answer: .....
question 5: GPS-coördinates (............. , ................); correct answer: .....
question 6: GPS-coördinates (............. , ................); correct answer: .....
etc., etc.
 
You can expand the number of questions by copying an allready existing question (multiple-choice or true-or-false) and . . .
- Up the id-number;
- ajust the linktarget IDs of the answers;
- ajust the 'previous'-, 'next'- (and skip) id numbers;
- make shure your last question links to "last"; 
- AND ALSO: copy a matching answer set (and ajust the answer ID-numbers to the new linktargets). Or else we will get stuck somewhere we don  know anything about and thats really bad)! 

When you expand the number of wrong answers to a question this has to be reflected in the answers below. 
In that case you have to copy-paste another (wrong) question (between <folder> and </folder>) and up the id-number to the new total number of answers to the question.

The option of 'cheating' is provided in the code in the form of a link 'skip this question' following 'previous question'. If you wish you can activate this feature by just deleting the html comment brackets you find under every question. 
