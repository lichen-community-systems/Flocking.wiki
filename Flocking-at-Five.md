# Flocking at Five Years Old

Five years ago today, on March 5, 2011, I made the [first commit](https://github.com/colinbdclark/Flocking/commit/aca54a7c12690a7b59876d0be4777475d32f9f09) to Flocking. At the time, I thought I was just making a little demo showing how to use the HTML5 <code><canvas></code> element with the then-new [Firefox Audio Data API](https://wiki.mozilla.org/Audio_Data_API).

Flocking is different from most of the other Web Audio libraries I've seen out there. 

Development on Flocking has been quiet recently, largely on account of my finishing an [MFA thesis](https://github.com/colinbdclark/mfa-thesis) and launching [a major new personalized accessibility project](http://www.ed.gov/news/press-releases/us-department-education-awards-20-million-increase-access-information-and-communication-technologies-individuals-disabilities). Throughout all this, I have been using Flocking extensively in my own creative practice. Flocking is an integral part in a number of my own videos, as well as in the soundtracks I created for work by . In particular, Flocking was used to create:

 * Two of my recent videos digital-processed videos, [In Passing](https://vimeo.com/129741379) and [Tofino](https://github.com/colinbdclark/tofino)
 * The soundtracks for [Izabella Pruska-Oldenhof](https://vimeo.com/izabellapruskaoldenhof)'s film, [Font Màgica](https://iffr.com/en/2016/films/font-m-gica) and her video installation, [Relics of Lumen](http://www.ryerson.ca/ric/exhibitions/Lumen.html).

I also have a number of major new features planned in the next year:

 * Integration of [Bergson](https://github.com/colinbdclark/bergson), a new scheduler I wrote specifically for Flocking. Bergson will provide a much more robust scheduling subsystem for Flocking, driven by the primary sample generation clock so that block-accurate actions can be scheduled in your compositions.
 * A complete refactoring of the Flocking <code>SynthDef</code> format, introducing _wire specifications_, which will finally allow for an easy and declarative way to define "diamond-shaped" signal graphs and other types of multiple input/output connections between unit generators in a Flocking synth.
 * Greater support for the Web Audio API, including the ability to interleaving Web Audio nodes with Flocking's JavaScript unit generators. This will provide a larger palette of signal processing algorithms, as well as greater performance when using Flocking in graphics- or interaction-heavy applications.
 * A vastly improved [live development environment](http://flockingjs.org/next/demos/playground/live), which will support the creation of Flocking instruments with multiple, synchronized representations; both [JSON5](https://github.com/amb26/json5)-based code as well as visual boxes-and-wires editing will be supported simultaneously, and valid changes to playing synths will be heard immediately. You can imagine where this might lead in terms of a different approach to live "coding," where changes can be targeted to synths on-the-fly as JSON5-based "diffs," enabling the creation of performance environments that symmetrically blend both GUI controls and live "data merging."