### Welcome to the google-earth-flyto-quiz wiki!


### Contents:
1. My dream
2. Instruction for non programmers (and teachers!)
3. Some tips & tricks


### 1. My dream

More than a decade after Google (Alphabet) acquired Keyhole I still dream of every teacher starting every schoolday of with exploring a 3D model of our planet. For the last ten years I contributed to this goal as Google Earth Community member 'Daarbennikweer' and as aotp.nl for customers.

Installation of (the original) Google Earth proved to be an obstacle for many but with the launch of (the new) Google Earth for Chrome and Android we witness the start of a serious competition in implementing 3D webfacing GIS. AGI pioneered in this field with the 'Cesium' project and strives even to implement all functionality of the OGC-KML standard. Until now the standard only for so called "earth browsers" but from now on for all webbrowsers! Besides WebGL we also have the very promissing 'Webassembly' initiative, which promises every programmer a chance to develop for the web. Now there's a chance!

The only way however to keep big business committed to this important race will be the emergence of a large user base. For that we need lots of accessible tools and applications which I can't build all by myself. This is why I put this KML template before the millions of developers on Github. 

I hope to see lots of branches and forks here that will help to realise my dream.

Best regards,
Dieter


### 2. Instruction for non programmers (and teachers!)

I tried to make this template so that everybody can just 'replace' and 'fill in'. More detailed instructions are included (in comments) in te code. Just try it!

If you  L E A V E   E V E R Y T H I N G   B E T W E E N   < >  that you don't understand alone you'll be fine! For instance: `<br>, <p> en <font color="#111111">` at the beginning of lines take care of a tidy layout.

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


### 3. Some tips & tricks

The correct answer needn't always be the second option. If you firts note down the number of the correct answers below you can easily adjust the code so that won't be the case.

question 1: GPS-coördinates (............. , ................); correct answer: .....  

question 2: GPS-coördinates (............. , ................); correct answer: .....  

question 3: GPS-coördinates (............. , ................); correct answer: .....  

question 4: GPS-coördinates (............. , ................); correct answer: .....  

question 5: GPS-coördinates (............. , ................); correct answer: .....  

etc., etc.
 
You can expand the number of questions by copying an allready existing question (multiple-choice or true-or-false) and . . .
- up the id-number;
- ajust the linktarget IDs of the answers;
- ajust the 'previous'-, 'next'- (and skip) id numbers;
- make shure your last question links to "last"; 
- AND ALSO: copy a matching answer set. And ajust the answer ID-numbers to the new link-targets (or else we will get stuck somewhere we don't know anything about and that would be really sad!)

When you expand the number of wrong answers to a question this has to be reflected in the answers below. 
In that case you have to copy-paste another (wrong) question (between <folder> and </folder>) and up the id-number to the new total number of answers to the question.

The option of 'cheating' is provided in the code in the form of a link 'skip this question' following 'previous question'. If you wish you can activate this feature by just deleting the html comment brackets you find under every question. 
