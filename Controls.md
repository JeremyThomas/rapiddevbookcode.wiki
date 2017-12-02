
# Winform Controls in this project

- **[DataTreeView](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/Controls/DataTreeView.cs)**. An enhanced version of this[Databound TreeView control](http://www.codeproject.com/KB/tree/bindablehierarchicaltree.aspx). 
It’s used in the [LINQPad Hierarchy Editor](LINQPadHierarchyEditor "LINQPadHierarchyEditor") and in the Organization Structure form in the AW example application.
- [HierarchyEditor](LINQPadHierarchyEditor&referringTitle=LINQPad), based on the DataTreeView, for displaying and editing[Adjacency List](http://articles.sitepoint.com/article/hierarchical-data-database) (self referencing) data. ([Available in LINQPad](LINQPadCustomVisualizer) )
- [GridDataEditor](GridDataEditor). Essentially a paged[DataGridView](http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx), implemented as a [UserControl](http://msdn.microsoft.com/en-us/library/system.windows.forms.usercontrol.aspx) containing an [ADGV.AdvancedDataGridView](https://adgv.codeplex.com/) and two[BindingNavigator](http://msdn.microsoft.com/en-us/library/b9y7cz6d.aspx)’s, one for the data and one for the pages. ([Available in LINQPad](LINQPadCustomVisualizer))
It is used in the [LINQPad DataEditor](LINQPadDataEditor "LINQPadDataEditor"), [Entity Data Browser](/EntityDataBrowser&referringTitle=LINQPad), [LINQPad Hierarchy Editor](LINQPadHierarchyEditor "LINQPadHierarchyEditor"), [QueryRunner](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/QueryRunner/QueryRunner.cs) control, [Object Inspector](ObjectInspector&referringTitle=Documentation) and the [Enumerable Debugger Visualizer](EnumerableDebugVisualizer "EnumerableDebugVisualizer")
- [Entity Browser](EntityDataBrowser) to browse and edit[LLBLGen Pro](http://www.llblgen.com/) entities from a database. ([Available in LINQPad](LINQPadCustomVisualizer) )
Examples of it being used outside [LINQPad](http://www.linqpad.net/) are in the[Northwind.Win Exe](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/Northwind/Northwind.Win/FrmEntityBrowser.cs) and in the [AW.Win Exe](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Win/frmMain.cs)
- [Object Inspector](ObjectInspector&referringTitle=Documentation) for browsing the properties of an object and any objects it references. ([Available in LINQPad](LINQPadCustomVisualizer) ) 
It is used by the [GridDataEditor](GridDataEditor)
- **[QueryRunner](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/QueryRunner/QueryRunner.cs)**. A query runner user control (poor man's version of[LINQPad](http://www.linqpad.net "LINQPad") using the [C# Script Engine](http://www.csscript.net "C# Script Engine")). 
It is used in the AW example application.


