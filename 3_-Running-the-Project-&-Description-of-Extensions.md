## Execute
Ensure that all required libraries are installed. Access final_cut.py and run (F5). Code will execute as follows:

<img width="462" alt="issue1" src="https://cloud.githubusercontent.com/assets/13541029/12076424/3f52c3c0-b179-11e5-9815-b8fa87f1d876.png"> 
 
There were two large guiding values for this project. Firstly and primarily, my intent was to meet the project requirements. Secondly, my intent was to have fun and use this as a case for applying what I’ve learned in the course and beyond, to provide a little bit of a more fun and dynamic user experience. Users are prompted to go one of a couple directions at this point with the help of a new raw_input function variable:

## Project Branch: Input “All” 
 User is taken to a pre-configured catalog of Pixar movies, built of custom classes linking to a parent in media.py and launching a web experience generated via fresh_tomatoes.py [2]. Web experience has been customized to provide additional information about the content presented [3] with the addition of a meaningful page title and catalog-entry-specific taglines.

[2] User responds “All” to initial prompt
 
<img width="460" alt="issue2" src="https://cloud.githubusercontent.com/assets/13541029/12076443/814ae35c-b179-11e5-9210-c8873fc24930.png">

[3] Pixar-Customized Website
 
<img width="451" alt="issue3" src="https://cloud.githubusercontent.com/assets/13541029/12076445/9ad9fdd0-b179-11e5-9ca2-7f5bf8ee9e90.png">
 

## Beta Branch: Input “Beta”
 User is advised of the Beta program and instructed as to how to participate [4]. 

[4] Beta Opt-In
 
<img width="457" alt="issue4" src="https://cloud.githubusercontent.com/assets/13541029/12076479/fcd0d69e-b179-11e5-8727-6a3f986d4608.png">

For the beta/extended functionality area, I became interested in the problem of handling novel and not-previously-defined user input.

Because of the option to input something novel/undefined, we now have to handle anything that a human comes up with. Some potential problem areas:	

### 	(1) Keyboard-Mashing (Typos and Invalid Words)
In final_cut.py, we call check_word using the raw input as the argument to protect against typos and cat-on-the-keyboard entries. check_word leverages urllib and the geturl function to connect to http://dictionary.reference.com/browse/ and determine whether redirected url matches requested query. Note on the concept here: dictionary.reference.com valid word urls match a specific convention. If a word is invalid we are redirected to a suggested entry page, which would not match our expectations and flags for invalid entry. If check fails, users are given an opportunity to try another entry. This problem area is addressed by my project.

### 	(2) Profanity
After we get the raw input, we call check_profanity using the input as an argument. check_profanity leverages urllib to connect to wdyl.com/profanity?q= and determine whether user input string matches a google-maintained database of not-so-nice words. Note: per Udacity lesson, wdyl.com returns a string value of true or false matching against a list that google maintains. It is likely that users could get creative and foil this check. If check fails, users are given an opportunity to try another entry. This problem area is addressed by my project.

### 	(3) Legitimate Movie Queries
Once we've passed our validation points, for the sake of the thought experiment we take a perhaps generous assumption that we are dealing with a legitimate movie query.	We have some specific goals in mind with regard to how we want to present this output. In this under-development area, we may not have met all of these goals yet:	
 (a) Trailer, Title, Poster, and Tagline populate a new, custom class of media.py defined by raw user input;
 
 (b) Trailer, Title, Poster, and Tagline are presented in format from modified fresh_tomatoes.py file provided in Udacity course (green_tomatoes.py);
 
 (c) All elements in the custom class are relevant to each other, that is, pertain to the same movie.
And finally:
 
 (d) No errors on the presentation layer.
To accommodate the under-development functionality, a modified fresh_tomatoes.py file was created to generate a different user experience in the beta area.
