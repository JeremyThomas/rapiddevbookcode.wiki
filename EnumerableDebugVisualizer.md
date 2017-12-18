
# Enumerable Debugger Visualizer

An enumerable [Debugger Visualizer for Visual Studio](http://msdn.microsoft.com/en-us/library/zayyhzts(v=vs.120).aspx) that displays any registered IEnumerable object such as a lists, collections, dictionaries and Linq enumerables in a [GridDataEditor](GridDataEditor "GridDataEditor") 
## [![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=827274 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=827272)

The [GridDataEditor](GridDataEditor "GridDataEditor") supports filtering, sorting and exporting.


## Installation

### Binary

###### <font size="3">- </font>[<font size="3">Version 3.2</font>](https://rapiddevbookcode.codeplex.com/releases/view/620823)
Download [AW.EnumerableVisualizer.2015.exe](https://rapiddevbookcode.codeplex.com/downloads/get/1561285) or[AW.EnumerableVisualizer.2013.exe](https://rapiddevbookcode.codeplex.com/downloads/get/1561287)  and run, you will be presented with this install screen:

[![image_thumb[1]](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=1561303 "image_thumb[1]")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=1561302)


You may need to run it as admin to install for all users.


###### <font size="3">- Earlier versions</font>


[Version 3](https://rapiddevbookcode.codeplex.com/releases/view/120880): Download[AW.EnumerableVisualizer.2012.exe](https://rapiddevbookcode.codeplex.com/downloads/get/827254)  and run:

####  


Download [AW.EnumerableVisualizer.dll(VS2008)](http://rapiddevbookcode.codeplex.com/releases/view/51056) or[AW.EnumerableVisualizer.dll(VS2010)](http://rapiddevbookcode.codeplex.com/releases/view/57678) then copy it to either of the debugger visualizers directories:[How to: Install a Visualizer](http://msdn.microsoft.com/en-us/library/sb2yca43.aspx)


Note, the binary is an ilmerge of the AW.DebugVisualizers.dll and its support assemblies.


### Source code

1. Repository code is downloadable from the source code tab, though I recommend using TortoiseSVN for the getting the source from the repository.
2. Build the solution AW.DebugVisualizers.sln
3. Run DebugDeploy.bat which copies AW.DebugVisualizers.dll and its support assemblies to %userprofile%\My Documents\Visual Studio 20XX\Visualizers.
or use [ILMerge-GUI](https://ilmergegui.codeplex.com/ "Graphical interface to the Microsoft ILMerge utility") to build a single executable from AW.DebugVisualizers.ilproj


### Note


Unfortunately you can't register a debugger visualizer for interfaces so every IEnumerable class must registered individually. The, over 500, mainly BCL, classes that are registered can be seen in the file[VisualizerRegistrations.cs](https://github.com/JeremyThomas/rapiddevbookcode/blob/LLBL_Pro_v4.2/AW.DebugVisualizers/VisualizerRegistrations.cs), you can easily add more to the source code.


If you wish to visualize a non-registered variable you can wrap the variable you want to inspect like this:**new System.WeakReference(variable\_to\_inspect)**in the same way that[http://code.google.com/p/linqpadvisualizer/](http://code.google.com/p/linqpadvisualizer/)  supports.


### How it works

Uses the Bi­na­ry­For­mat­ter se­ri­al­iz­er.

Strategy is:
<font color="#2e75b6">if</font> the items are serializable <font color="#2e75b6">
then</font>
  <font color="#2e75b6">if</font> the enumerable is also serializable <font color="#2e75b6">
then</font>
    serialize the enumerable
<font color="#2e75b6">else</font>
  create an ObjectListView to contain the items and serialize that.
Full back is to:
Copy the enumerable to a DataTable and serialize that.


### Lists of other Debugger Visualizers
[Dotnetpowered Debugger Visualizers List](https://bitbucket.org/brianritchie/wiki/wiki/Debug%20Visualizers%20List)
[Comprehensive list of Debugger Visualizers for Visual Studio](http://alexpinsker.blogspot.com/2009/06/comprehensive-list-of-debugger.html)
### Universal Debugger Visualizers

[LINQBridgeVs](https://github.com/nbasakuragi/LINQBridgeVs "https://github.com/nbasakuragi/LINQBridgeVs") ([LINQBridgeVs SV extension](http://visualstudiogallery.msdn.microsoft.com/8ede652c-396f-4dc9-bc4f-c88f9b8291d2 "http://visualstudiogallery.msdn.microsoft.com/8ede652c-396f-4dc9-bc4f-c88f9b8291d2")) (Uses LINQPad, adds VS command to generate a Debugger Visualizer for all types in the selected project)

[https://oceanware.wordpress.com/mole-visual-studio-debugger-visualizer](https://oceanware.wordpress.com/mole-visual-studio-debugger-visualizer) [http://www.codeproject.com/Articles/22576/Mole-For-Visual-Studio-With-Editing-Visualize-All](http://www.codeproject.com/Articles/22576/Mole-For-Visual-Studio-With-Editing-Visualize-All "http://www.codeproject.com/Articles/22576/Mole-For-Visual-Studio-With-Editing-Visualize-All")



### Other collection Debugger Visualizers

[http://www.adamdawes.com/programming/vs2005/adcollectionsvisualizer.html](http://www.adamdawes.com/programming/vs2005/adcollectionsvisualizer.html) (VS2010 and below)
[http://www.codeproject.com/Articles/25268/A-Generic-List-and-Dictionary-Debugger-Visualizer](http://www.codeproject.com/Articles/25268/A-Generic-List-and-Dictionary-Debugger-Visualizer) (VS2010 and below with source)

[LINQPad Debugger Visualizer for VS2010 and earlier](http://code.google.com/p/linqpadvisualizer/),[LINQPad Debugger Visualizer for VS2013](https://github.com/Kyle123/linqpadvisualizer/issues/5) (Recommend [LINQBridgeVs](https://github.com/nbasakuragi/LINQBridgeVs "https://github.com/nbasakuragi/LINQBridgeVs") instead)
https://www.codeproject.com/Articles/1181451/Visual-Studio-Collection-Visualizers

[Visual Studio Watchers](https://vsdatawatchers.codeplex.com "https://vsdatawatchers.codeplex.com") (VS2012 and below)

[http://www.antoniob.com/visual-studio-list-debugger-visualizer.html](http://www.antoniob.com/visual-studio-list-debugger-visualizer.html) (VS2015, VS2013 and VS2012)

### Objects that can have debugger visualizers:
[You can write a custom visualizer for an object of any managed class except for Object or Array](http://msdn.microsoft.com/en-us/library/e2zc529c.aspx)
[Debugger visualizers won't work on interface types](http://weblogs.asp.net/fbouma/archive/2006/02/06/437536.aspx)
[Debugger visualizers won't work on nested classes in VS2008](http://social.msdn.microsoft.com/Forums/en-US/vsdebug/thread/93d53290-998e-48ad-98bc-9fcd9e642f57)


### Other debugger visualizers Links

[Visual Studio Debugger Visualizers: what I wish I’d known](http://pixelanalytics.co.uk/?p=56 "http://pixelanalytics.co.uk/?p=56")

[http://stackoverflow.com/questions/787334/how-to-keep-visual-studio-debugger-visualizers-from-timing-out](http://stackoverflow.com/questions/787334/how-to-keep-visual-studio-debugger-visualizers-from-timing-out "http://stackoverflow.com/questions/787334/how-to-keep-visual-studio-debugger-visualizers-from-timing-out")

[http://karlshifflett.wordpress.com/2011/04/04/extending-mole-2010s-reach-mole-type-loader/](http://karlshifflett.wordpress.com/2011/04/04/extending-mole-2010s-reach-mole-type-loader/ "http://karlshifflett.wordpress.com/2011/04/04/extending-mole-2010s-reach-mole-type-loader/")

[VSIX : Support for Debugger visualizer](http://connect.microsoft.com/VisualStudio/feedback/details/473105/vsix-support-for-debugger-visualizer)

### Other debugging Links

[http://blogs.msdn.com/b/habibh/archive/2009/09/21/coverage-of-the-visual-studio-2010-historical-debugger.aspx](http://blogs.msdn.com/b/habibh/archive/2009/09/21/coverage-of-the-visual-studio-2010-historical-debugger.aspx "http://blogs.msdn.com/b/habibh/archive/2009/09/21/coverage-of-the-visual-studio-2010-historical-debugger.aspx")

<font color="#ffffff">Collection Debugger Visualizer, List Debugger Visualizer</font>
