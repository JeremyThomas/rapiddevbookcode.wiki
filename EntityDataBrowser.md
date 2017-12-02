
# Entity Data Browser


A [User Control](https://msdn.microsoft.com/en-us/library/system.windows.forms.usercontrol(v=vs.110).aspx) that lets you browse, view and edit the data in a database via the mapped[LLBLGen Pro](http://www.llblgen.com/ "LLBLGen Pro") entities.
It consists of 2 panels: a schema tree view similar to [LINQPad](http://www.linqpad.net "LINQPad"), and a [GridDataEditor](GridDataEditor) showing the entities of the selected type.



[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=rapiddevbookcode&DownloadId=1572809 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=rapiddevbookcode&DownloadId=1572808) 
***Fig 1.** Using the Entity Browser to view all the AddressType entities in an AdventureWorks DB.*


## Usage


It is used in the [LLBLGen Entity Browser](LLBLGen%20Entity%20Browser "LLBLGen%20Entity%20Browser").
It is one of the [LINQPad Custom Visualizers](LINQPadCustomVisualizer "LINQPadCustomVisualizer")  bundled with the [LLBLGen Pro Driver for LINQPad](LLBL4linqpad.html "LLBL4linqpad") and and is launched from [LINQPad](http://www.linqpad.net "LINQPad") with this command:


```
this.BrowseData()
```


Examples of other uses are in the [Northwind.Win Exe](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/Northwind/Northwind.Win/FrmEntityBrowser.cs) and in the [AW.Win Exe](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Win/frmMain.cs)



The full class name for the the [User Control](https://msdn.microsoft.com/en-us/library/system.windows.forms.usercontrol(v=vs.110).aspx) is: [AW.Winforms.Helpers.LLBL.UsrCntrlEntityBrowser](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers.LLBL/UsrCntrlEntityBrowser.cs).


## Options

### Schema Options

- UseSchema - Use Table Schema to group the Entities
- PrefixDelimiter - Table Prefix Delimiter to group Entities by (e.g. with a delimiter of \_ table Sales\_Order would grouped into a node called Sales)


### Grid Options

- EnsureFilteringEnabled - Specifies whether filtering is enabled in the grid, even if the underlying collection doesn't support it.
- PageSize – The number of rows per page in the grid. Zero to turn paging off.
- CascadeDeletes - Deletes cascade non-recursively to children of the selected entity.


### Entity Lifetime Options

- CacheDurationInSeconds - Specifies the duration that the query's result set should be cached for. Zero to turn caching off.
- UseContext – Specifies whether a [Context](http://www.llblgen.com/documentation/4.2/LLBLGen%20Pro%20RTF/Using%20the%20generated%20code/Adapter/gencode_usingcontext_adapter.htm)/[Data Scope](http://www.llblgen.com/documentation/4.2/LLBLGen%20Pro%20RTF/Using%20the%20generated%20code/gencode_datascopes.htm "http://www.llblgen.com/documentation/4.2/LLBLGen%20Pro%20RTF/Using%20the%20generated%20code/gencode_datascopes.htm") is used for entity fetches, if true then entities will remain dirty until saved or reverted, i.e. the entity stays in memory and will be reused even if re-fetched.



ADO.NET


- CommandTimeOut - The timeout value (in seconds) to use with the ADO.NET data fetching


## Todo

- Currently it only works for [LLBLGen Pro](http://www.llblgen.com/ "LLBLGen Pro"), maybe one day make an Entity Framework version
- Add a [HierarchyEditor](LINQPadHierarchyEditor&referringTitle=LINQPad)
- Add a refresh to reload the grid


