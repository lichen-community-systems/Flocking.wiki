# Flocking Documentation

* The [Flocking docs directory](https://github.com/colinbdclark/Flocking/tree/master/docs) contains  documentation about Flocking
* The short [Getting Started: The Simplest Way](https://github.com/colinbdclark/Flocking/blob/master/docs/getting-started.md) tutorial provides a basic tutorial for getting up and running with Flocking. You can cut and paste the sample code for your own applications.
* The Flocking unit generators file contains the implementation of all the unit generators in the system. For the ones that aren't documented, you can see all of their inputs in the "fluid.defaults" blocks scattered throughout the file. Here's [an example](https://github.com/colinbdclark/Flocking/blob/master/flocking/flocking-ugens.js#L3500-L3511).
* Some example instruments for Flocking are being compiled in [this repository](https://github.com/colinbdclark/flocking-examples).
* Some examples of more [complicated instruments and compositions](https://github.com/colinbdclark/compositions).
* Many of the basic concepts of Flocking come from SuperCollider, which you can download and follow one or more of the [good tutorials](http://supercollider.sourceforge.net/learning/). 
* The [SuperCollider book](http://www.amazon.ca/SuperCollider-Book-James-McCartney/dp/0262232693/ref=sr_1_1?ie=UTF8&qid=1399580723&sr=8-1&keywords=supercollider+book) is also a great resource.

# Learning HTML and JavaScript

* Code Academy has some nice-looking tutorials on [HTML and CSS](http://www.codecademy.com/tracks/web) and [JavaScript](http://www.codecademy.com/tracks/javascript)
* [Eloquent JavaScript](http://eloquentjavascript.net/) is quite a good JavaScript book, and is available both online and in printed form.

# Web Programming Libraries

* You'll probably find that web programming isn't nearly as fun without [jQuery](http://jquery.com/)
* [Fluid Infusion](https://github.com/fluid-project/infusion) is the application framework that underpins the architecture of Flocking

# Web Audio Controls and GUI Libraries

* [Jim Knopf](http://eskimoblood.github.io/jim-knopf/) provides some nice, accessible, cross-platform knobs.
* The [Automagic Music Maker](http://www.automagicmusicmaker.com/) provides a SVG-based keyboard and grid for triggering notes. It was built specifically for Flocking.
* [Kiev II](http://kievii.net/examples.html) is an amazing-looking collection of web music UI controls. They're not fully accessible to people using the keyboard, and have some issues, but they sure are awesome looking.
* [Web Audio Controls](https://github.com/g200kg/webaudio-controls) are also beautiful.

# Interfacing with Physical Controllers
* [osc.js](http://github.com/colinbdclark/osc.js) is a fully spec-compliant Open Sound Control library that runs in both the browser and in Node.js
* [Myo-OSC](https://github.com/thalmic-alpha/MyOSC) is a library that exposes data from the Myo controller via OSC
* [Myo-Socket.io](https://github.com/thalmic-alpha/myo-socket.io-we) is also a Web Sockets-based library for sending Myo data to the web
* [Leap Grains](https://github.com/colinbdclark/compositions/tree/master/leap-grains) is an example of using the Leap Motion controller with Flocking, and includes some unit generators for using Leap data to modulate a Flocking synth.