### Kompren User Guide

* [Requirements and Installation](https://github.com/arnobl/kompren/wiki/Home#requirements-and-installation)
* [Description](https://github.com/arnobl/kompren/wiki/Home#description)
* [Cite Kompren](https://github.com/arnobl/kompren/wiki/Home#cite-Kompren)
* [Create a new Kompren Model Slicer](https://github.com/arnobl/kompren/wiki/Home#create-a-new-kompren-model-slicer)
* [Examples of Kompren Slicers](https://github.com/arnobl/kompren/wiki/Home#examples-of-kompren-slicers)
* [Visualising Metamodels with Explen](https://github.com/arnobl/kompren/wiki/Home#visualising-metamodels-with-explen)

### Video Demonstration

The following video explains how to start with Kompren and describes how to create a model slicer. There is no sound yet, so it is advised to read papers on Kompren or to look at examples before watching it.<br/>

Click on the following picture to start or download the video.<br/>
If you cannot read Webm videos within your browser, update it or download the video to read it with VLC.

[![video](http://people.irisa.fr/Arnaud.Blouin/files/screenshotKompren.png)](http://people.irisa.fr/Arnaud.Blouin/files/komprenTutorial.webm)

The 3 model slicers of the demonstration are:
* [Metamodel footprinter](https://github.com/arnobl/kompren/tree/master/kompren-examples/examples.k3TransfoFootprint)
* [Metamodel pruner](https://github.com/arnobl/kompren/tree/master/kompren-examples/examples.strictEcore)
* [Metamodel Visualization](https://github.com/arnobl/kompren/tree/master/explen/org.inria.diverse.kompren.explen.slicer)

### Requirements and Installation
To run latexdraw, Java 7 (at least) must be installed. You can check your Java version here: https://www.java.com/en/download/installed.jsp.

The simplest way to use Kompren is to [download the Diverse Studio](https://ci.inria.fr/diverse-commons/job/diverse-studio/) (an Eclipse IDE supplemented with all the required plugins).

Otherwise, you can install manually the required plugins into our Eclipse (version 4.3 at least) using update sites: [EMF](http://www.eclipse.org/modeling/emf/), [Xtend] (http://www.eclipse.org/xtend/download.html), and [Kermeta3](http://www.kermeta.org/k3/update/).

The use of Maven is also strongly recommended to easily add the required dependencies. Maven can be used within Eclipse using the Maven Eclipse plugin or in command line (e.g. mvn eclipse:eclipse for configurating your project using the POM file).
If you do not want to use Maven, you can add the dependencies manually (project properties -> add library -> find the required jar files in your Eclipse installation, or convert your project as a plugin project to edit the manifest and its dependencies).

To install Kompren, the following update should be used: http://www.kermeta.org/kompren/update/

Development bundles are available on the [Kompren Jenkins](https://ci.inria.fr/kompren/).

### Description

Inspired by program slicing, model slicers are tools that extract a subset of model elements for a specific purpose. Model slicers provide a mechanism to isolate and focus on parts of the model, thereby improving the overall analysis process. Model slicers find application in different domains. For instance in model-driven engineering, given a model operation on a large metamodel, model slicing can extract the effective metamodel used by the operation, for various purposes: model operation comprehension, analysis, etc. Similarly in human-computer interaction, understanding and manipulating large models require visualization techniques to provide meaningful navigation capabilities. Model slicing can be used to slice large models graphically. It thus permits users to focus on model elements of interest thanks to visualisation techniques based on model slicing.

Kompren is a DSML to model model slicers for a particular domain (captured in a metamodel). The knowledge gained from practical experience and current model slicers, lead to the design choices of the Kompren language. The primary objective of Kompren is the selection of classes and properties in an input metamodel. Kompren promotes the definition of slicers that slice all necessary elements to make the slice a valid instance of the input metamodel. Kompren also facilitates the relaxation of the conformance required by the input metamodel. Kompren offers a set of language features to generate model slicers that can still be parameterized to process the model slice for a specific purpose. The different characteristics of Kompren tackle two goals for our generative approach: automatically building model slicers for any DSML; have model slicers that can extract different forms of slices, depending on the purpose of the slice.

The Kermeta implementation of Kompren is distributed under the terms of the GNU General Public License and the EPL license.

### Cite Kompren

You can refer to this SoSyM paper:

[Blouin A., Combemale B., Baudry B., Beaudoux O. Kompren: Modeling and Generating Model Slicers, Journal of Software and Systems Modeling (SoSyM), 2012](http://hal.inria.fr/docs/00/74/65/66/PDF/slicer.pdf)

`@ARTICLE{BLO12b,`<br/>
  `author = {Arnaud Blouin and Benoit Combemale and Benoit Baudry and Olivier Beaudoux},`<br/>
  `title = {Kompren: Modeling and Generating Model Slicers},`<br/>
  `journal = {Software and Systems Modeling (SoSyM)},`<br/>
  `year = {2012},`<br/>
  `pages={1-17},`<br/>
  `publisher = {Springer-Verlag}`<br/>
`}`

Applications of Kompren:<br/>
[_Slicing-based Techniques for Visualizing Large Metamodels_, Arnaud Blouin, Naouel Moha, Benoit Baudry, Houari Sahraoui, VISSOFT'14 NIER Track, 2014](http://hal.inria.fr/docs/01/05/62/17/PDF/vissoft14Blouin.pdf)

### Create a new Kompren Model Slicer

You have to use Eclipse as described in the [first section](https://github.com/arnobl/kompren/wiki/Home#requirements-and-installation).
Then, follow these steps:<br/>
1. Get a [template of Kompren project from github](https://github.com/arnobl/kompren/blob/master/kompren-examples/eclipseProjectTemplate.zip?raw=true) to be imported in Eclipse. This template project also contains a [POM file](https://github.com/arnobl/kompren/tree/master/kompren-examples/eclipseProjectTemplate/pom.xml) that defines the dependencies and the compilation process.<br/>
2. The Kompren model slicer can be found in the folder `src/main/model`. While editing this model, the Xtend code is automatically generated in the folder `src/main/kompren-gen`. Do not edit these files. These Xtend classes are then automatically compiled in Java in the folder `src/main/xtend-main`. **A current Eclipse (or Xtext) bug does not permit the Xtend classes to be automatically compiled. So, after having edited a Kompren slicer, remove the source folder that contains the Java files generated by Xtend, i.e. normally the folder src/main/xtend-gen.**

### Examples of Kompren Slicers

We developed several examples of model slicers [stored on our github repository](https://github.com/arnobl/kompren/tree/master/kompren-examples).

### Visualising Metamodels with Explen

Explen is a metamodel visualiser developed to illustrated the benefits of slicing metamodels to understand them.
This visualiser embeds slicing-based visualisation features developed on the top of Kompren.
These features permit to show the inheritance or sub-inheritance tree of a given class.
Another feature permit to prune a minimal metamodel from a given class.
[Explen is freely available (Java 8 required)](http://people.irisa.fr/Arnaud.Blouin/files/fr.inria.diverse.kompren.explen-3.0.0-SNAPSHOT-bin.zip).

This prototype can load ecore metamodels (using the button load or by drag-and-dropping them into the viewer.

![Explen](http://people.irisa.fr/Arnaud.Blouin/files/explen.png)

All the code is available [on github](https://github.com/arnobl/kompren/tree/master/explen).
