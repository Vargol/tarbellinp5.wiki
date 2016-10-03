Welcome to the tarbellinp5 wiki!

Due to Flash's unpopularity and Java being nigh on impossible to use in a modern browser,
it dawned on me one of my favourite webpages [The Gallery of Computation](http://www.complexification.net) by Jared Tarbell
is likely to become lost to the ever onwards match of technology.

So I've decided to port some of my favourite Applets to p5.js the Javascript spin off
from Processing which was used for many of Jared's originals. 

So far I've ported versions of Substrate, BubbleChamber and Node.Garden .

I'm also slowly putting together webpages to run them starting with...


http://vargol.github.io/tarbellinp5/bubblechamber.html

Click with your mouse to start, press space to create a mass collision.


http://vargol.github.io/tarbellinp5/substrate.html

http://vargol.github.io/tarbellinp5/substrate_o.html

Two versions of substrate, the first is more colourful, the later uses the originals more subdued colour scheme.


http://vargol.github.io/tarbellinp5/nodegarden.html

http://vargol.github.io/tarbellinp5/nodegardena.html

Two versions of Node Garden. The first follows the original, blending images to make the specular
nodes. This is very slow in Firefox on Windows and broken when using I.E. 11.
The second version just draws the node using three images with an alpha channel, hopefully that'll work better on Firefox and IE.

Click with your mouse button to draw a new garden.

http://vargol.github.io/tarbellinp5/intersectionm.html

http://vargol.github.io/tarbellinp5/intersectionmoff.html

Two versions of Intersection Momentary. The first is a fairly straight forward port of the original.
The only issue with it is that on Safari it runs at a few seconds per frame. I've not tried Chrome
to see if it suffers from the same problem, that canvas's getImageData is very slow. Works fine
in Firefox though.

The second version uses a off screen array to draw too, luckily the original sketch only draws points.
It runs so much faster that for this version I've used a canvas twice the size and double the number of rings
and it still draws at a fair rate.
  
