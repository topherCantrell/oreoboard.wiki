# Zoe

Zoe is a programming language for LED animations. The language is very BASIC-like and designed to be simple and performant.
  
Zoe programs compile into byte codes that run on a custom VM on the Parallax Propeller board (the Oreo Board).
  
The language syntax will edit visually within a JavaScript editor.

# Basics

Zoe programs are written as functions that call one another. All variables are global. There are no local variables, and you do not pass arguments to a function or return values from them.

Zoe commands are single lines. There is no semicolon or other marker on the end of the line. Spaces are ignored. Commands are not case sensitive.

The best way to write Zoe programs is to modify an existing example. Examples and command-references follow.

# Events and INIT

Every Zoe program must have an "init" function. This function is called at startup.

Other functions are called in response to events sent to the board through the serial link. 

<h1>Language Reference</h1>
  
  <h2>VAR and Math</h2>
  
  <h2>PAUSE(TIME=?)</h2>
     
  <h2>CONFIGURE(OUT=?, LENGTH=?, HASWHITE=?)</h2>  
  
  <h2>DEFINECOLOR(COLOR=?, W=?, R=?, G=?, B=?)</h2>
  
  <h2>STRIP.SOLID(COLOR=)</h2>
  
  <h2>STRIP.SET(PIXEL=, COLOR=)</h2>
  
  <h2>PATTERN(NUMBER=) { ... }</h2>
  
  <h2>STRIP.PATTERN(X=?, Y=?, PATTERN=?, COLOROFFSET=?)</h2>