
## Four LINQPad Custom Visualizers


I have created two packages of [LINQPad Custom Visualizers](http://www.linqpad.net/CustomVisualizers.aspx), the first, [AW.LinqPadCustomVisualizers.V2.0.zip](https://rapiddevbookcode.codeplex.com/downloads/get/847551) , is non-[LLBLGen Pro](http://www.llblgen.com/ "LLBLGen Pro") specific and exposes these 3[Controls](Controls&referringTitle=Documentation) to [LINQPad](http://www.linqpad.net/) to be displayed in the output panel: the [GridDataEditor](GridDataEditor), [HierarchyEditor](LINQPadHierarchyEditor "HierarchyEditor") and [Object Inspector](ObjectInspector "Object Inspector"). 
The second package is my [LLBLGen Pro Data Driver](LLBL4linqpad.html) which contains the first package with additional [LLBLGen Pro](http://www.llblgen.com/ "LLBLGen Pro") specific calls to those visualizers, plus an additional control: the[Entity Explorer](Entity%20Explorer).


### 1: DisplayInGrid


This displays the results of a [LINQPad](http://www.linqpad.net "LINQPad") query in the [GridDataEditor](GridDataEditor "http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx") in the output panel to enable filtering of the data via the UI and editing of[LLBLGen Pro](http://www.llblgen.com/ "LLBLGen Pro") entities, as the[LINQPad](http://www.linqpad.net "LINQPad") grid can only edit LINQToSQL entities.
DisplayInGrid shows the normal properties that a datagridview would show plus public fields - this has been done as it seems the automatic LINQToSQL datacontext uses fields rather than properties.
DisplayInGrid returns an empty enumeration rather than void simply so it can be used with the[LINQPad](http://www.linqpad.net "LINQPad") expression language where the output gets piped to the dump command which throws and error if it returns void.


#### Saving changes


To save the changes to the DB a DataEditorPersister must be supplied, except for LINQToSQL and LLBL queries, where there are extension methods which use built-in LINQToSQL and LLBL DataEditorPersisters. If no[DataEditorPersister](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL%20Pro v4.1/AW.Winforms.Helpers/Controls/DataEditorPersister.cs) is provided then the [GridDataEditor](GridDataEditor "http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx") will be in a readonly mode.


#### Example


NutShell DB (included with [LINQPad](http://www.linqpad.net "LINQPad") samples)


```
Customers.DisplayInGrid()
```

#### Usage

Call one of the overloads and variations of the DisplayInGrid extension method listed here:[LLBL](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.LLBLGen.DataContextDriver/CustomVisualizers.cs), [Other](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.LinqPadExtensions/CustomVisualizers.cs)



### 2: DisplayHierarchyInTree


This displays the results of a [LINQPad](http://www.linqpad.net "LINQPad") query in the [HierarchyEditor](LINQPadHierarchyEditor&referringTitle=LINQPad) in the output panel for displaying and editing [Adjacency List](http://articles.sitepoint.com/article/hierarchical-data-database) (self referencing) data in a tree.


#### Example


An example of this data is the HumanResources.Employee table in the adventureworks DB.


```
Employee.ToEntityCollection().DisplaySelfServicingHierarchyInTree("EmployeeID", "ManagerID", "EmployeeDisplayName") 

```


Which display in the [LINQPad](http://www.linqpad.net "LINQPad") output panel like so:
[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839097 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839096)
As well as the treeview there is a propertygrid showing the currently selected node and a grid showing all the children of that node.


#### Usage

Call one of the overloads and variations of the DisplayHierarchyInTree extension method listed here:[LLBL](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.LLBLGen.DataContextDriver/CustomVisualizers.cs), [Other](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.LinqPadExtensions/CustomVisualizers.cs)
You need to supply the name of the identity property, the parent property name and the name of the property to be displayed in the tree. You can optionally supply an[DataEditorPersister](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/Controls/DataEditorPersister.cs) to persist any changes you make.



### 3: Inspect


This displays an [Object Inspector](ObjectInspector&referringTitle=Documentation "Object Inspector") for browsing the properties of an object and any objects it references in the output panel.


#### Example


NutShell DB (included with [LINQPad](http://www.linqpad.net "LINQPad") samples)


```
Customers.First().Inspect()
```





### 4: Explore


This displays an [Entity Explorer](Entity%20Explorer) to browse and edit [LLBLGen Pro](http://www.llblgen.com/) entities from a database in the output panel.


#### Example

```
this.Explore()
```

#### Usage

Call the Explore extension method listed here: [LLBL](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.LLBLGen.DataContextDriver/CustomVisualizers.cs)





### Installation


If you are using the [LLBLGen Pro Data Context Driver](LLBL4linqpad&referringTitle=LINQPad) this is included and should be available for queries using this driver.
If not, download [AW.LinqPadCustomVisualizers.V2.0.zip](https://rapiddevbookcode.codeplex.com/downloads/get/847551) and then unzip to the [LINQPad](http://www.linqpad.net "LINQPad") plugins folder (usually %USERPROFILE%\Documents\LINQPad Plugins).


#### For version history see release notes in download pages: [Version 2.0](https://rapiddevbookcode.codeplex.com/releases/view/122441 "https://rapiddevbookcode.codeplex.com/releases/view/122441"), [Version 1.0](https://rapiddevbookcode.codeplex.com/releases/view/77305)


Other [LINQPad Custom Visualizers](http://www.linqpad.net/CustomVisualizers.aspx)


- [LINQPadSpy](https://github.com/vincpa/linqpadspy "https://github.com/vincpa/linqpadspy") - shows decompiled sources from queries which have been compiled by LINQPad allowing one to see any additional compiler generated code
- [Histograms and LinqPad](http://www.shotgunventure.com/?tag=linqpad "http://www.shotgunventure.com/?tag=linqpad")
- [LINQPad.QueryPlanVisualizer](http://www.aboutmycode.com/miscellaneous/introducing-linqpad-queryplanvisualizer/ "http://www.aboutmycode.com/miscellaneous/introducing-linqpad-queryplanvisualizer/") - view query execution plan and missing indexes

