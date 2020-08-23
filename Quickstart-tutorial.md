# Introduction

This tutorial shows, how to search your code for duplicate code fragments using XsDupFinderWin. 

For demonstration purposes, the _XSharp.Rdd_ project from the _runtime_ folder of the [XSharp Public repository](https://github.com/X-Sharp/XSharpPublic) was used.

# Analysis settings

First, the settings for the duplicate analysis must be defined. After starting XsDupFinderWin, the main form shows the available setting fields. 

[[images/XsDupFinderWin-Config.png]]

The _Source code directory_ defines the location of the code-files. The output of the analysis will be saved in the _Output directory_. The _Cache filename_ defines the location of the cache database file, that is contains the parsed source code files.

The _Min. lines for duplicate fragment_ defines the minimum number of consecutive statements that must be equal before a code fragment will be counted as duplicate code fragment. As an additional option, the _Min. lines for duplicate method_ allows to defines a smaller number of statements a method must contain before be counted as duplicate method.

Once all values are configured, the settings can be saved using the _Save settings_ button.

# Analysis

After clicking the "Start analysis" button, XsDupFinder starts to parse the source code files and saves the result in the cache database file. Depending of the size of the source code, this takes a while. On conclusion of the analysis, XsDupFinder creates two Files in the output directory:

* duplicates.json contains the result as json file. 
* duplicates.html contains the result formatted as html file

# Interpretation of the duplicates.html file

The duplicates.html is divided in the three sections configuration, summary and fragments.

[[images/DuplicatesResult.png]]

The configuration contains the settings used in the analysis. The summary shows the number of duplicate code-fragments and is followed by the list of the code fragments.

## Fragments

Each fragment shows a sequence of statements, that were found more then once in the analyzed code and match the settings.

[[images/Fragment.png]]

The header of each fragment shows it's id, the number of duplicate code lines and the number of locations, that contain this code fragment. 

If the fragment overlaps with other fragments, then the ids these fragments are listed as _Overlapping fragments_. 

The table lists all the files/methods, where the sequence of statements was found. _Startline_ and _endline_ define the exact location of the code fragment in the file. _% of method_ indicated what's the percentage of duplicate code inside the method. 100% means that the complete method is duplicated.