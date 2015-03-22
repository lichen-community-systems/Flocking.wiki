# Flocking Release Plan

## 0.2.0: Internal Refactoring
* :white_check_mark: Migrate website to more reliable hosting and change to stable branch
* :white_check_mark: Migrate mailing lists to the Fluid Project
* Ability to record to a buffer and save it as a WAVE file
* Improved factoring of core components (merge in the graphical-ioc branch)
* Performance improvements
  * Functions + state for main sample processing loop
  * Optimize all hot paths
  :white_check_mark: remove Infusion events and invokers from the main processing loop
* <code>flock.define()</code> for more easier declarative coding
* ["Generous" JSON parser](https://github.com/colinbdclark/generous-json) and CodeMirror mode that supports unquoted keys and comments
* Expression parser that supports mathematical expressions, references to constants, etc. in JSON

## 0.3.0: Live coding support
* Refactor [eight by eight](https://github.com/colinbdclark/compositions/tree/master/eightbyeight) into new "live data" environment
* Add the ability to load a JSON file containing a band/synthDef
* On the fly modification of synth parameters converted into change specifications using the ChangeApplier

## 0.4.0: Web Audio Islands
* SignalEvaluator
* JSON Specification for wiring up WebAudio nodes ([sketches](https://gist.github.com/colinbdclark/09ebaf3306448ddbdada))
* Refactor graphical renderer to support wire specifications

## 0.5.0: Return of the Visual Playground
 * Rewrite the visual playground and underlying synthDef/ugenDef parsing logic
 * Graceful handling of parsing and rendering errors (to make writing code while visualizing it smoother)
 * Optimize the rendering performance

## 0.6.0: Input Mapping
* Input mapper 
* Finish MIDI support
* Out of the box support for OSC.js

## 0.7.0: Documentation
* Awesome getting started tutorial
* Documentation for all unit generators
* How to reuse and extend other synths

## 0.8.0: New Scheduler
* New scheduler API, including the ability to:
 * create synths
 * manipulate the environment (e.g. add synths, remove them)
 * destroy old synths
 * support for value expressions (e.g. ${synth.freq})
* Block-accurate, inline scheduler

## 0.9.0: Unit Generator Performance Optimization
* Functions + state for all unit generators

## 1.0.0: Collaborative Playground
* Support for file management
  * Create, delete, save
* New view for selecting and creating
* OAuth integration with Github
* Gist persistence manager
* PouchDB-based local caching, wrapped with a similar REST-style API to Gist’s

# Shipped

## 0.1.0: Essential Unit Generators and Better WebAudio API Integration
* :white_check_mark: Sample-accurate change unit generator
* :white_check_mark: [Envelope generator](https://github.com/colinbdclark/Flocking/issues/8)
* :white_check_mark: [WebAudio API-based audio file decoding](https://github.com/colinbdclark/Flocking/issues/68)
* :white_check_mark: [Support for MediaElementAudioSourceNode](https://github.com/colinbdclark/Flocking/issues/87)
* :white_check_mark: [User-specifiable channel counts](https://github.com/colinbdclark/Flocking/issues/88) (rather than always using the max)
* :white_check_mark: [Band-limited oscillators](https://github.com/colinbdclark/Flocking/issues/89)
