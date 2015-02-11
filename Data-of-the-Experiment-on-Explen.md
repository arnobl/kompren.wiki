## Data used to perform the experiments on Explen and Ecore Tools

### Download

All the data are packaged into a single ZIP archive (more than 650 MO):
[http://people.irisa.fr/Arnaud.Blouin/files/explenExperiments.zip](http://people.irisa.fr/Arnaud.Blouin/files/explenExperiments.zip)

### Requirements

Linux and Java 6 are required to run the Eclipses.

### Content

eclipseTuto: the eclipse used to execute the training sessions<br/>
eclipseXP: the eclipse used to do the experiments<br/>
tutoGit and xpGit: git repositories used to re-initialise the views when using Ecore Tool. DO NOT TOUCH IT.

### Configuration and Execution

In each Eclipse folder is contained the corresponding Eclipse workspace (wsXP).<br/>
This workspace contains the 2 projects used during the experiments: kompren.gwelet, the former name of Explen; org.eclipse.emf.ecoretools.diagram, the Ecore Tools plugins modified for the experiments as described in the paper.<br/>
Explen can be launched as a standard Java application through Eclipse.<br/>
Ecore Tools can be launched as an Eclipse application through Eclipse.<br/>
Launchers are already created.

Configuration files are stored in each project (in kompren.gwelet/src/resources/config and org.eclipse.emf.ecoretools.diagram/resources/config).<br/>
These configuration files can be modified to set the metamodel to use and the questions to asked.<br/>
Questions are hard-coded in both the modified versions of Explen and Ecore Tools.
