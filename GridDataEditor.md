
GridDataEditor is a essentially a paged [DataGridView](http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx "http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx"), implemented as a [UserControl](http://msdn.microsoft.com/en-us/library/system.windows.forms.usercontrol.aspx) containing an [ADGV.AdvancedDataGridView](https://adgv.codeplex.com) and two[BindingNavigator](http://msdn.microsoft.com/en-us/library/b9y7cz6d.aspx "http://msdn.microsoft.com/en-us/library/b9y7cz6d.aspx")’s, one for the data and one for the pages.


### Features beyond a standard [DataGridView](http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx "http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx")

- Paging, which can be set to any size but defaults to 30 rows
- Filterable and searchable, thanks to be based upon [ADGV.AdvancedDataGridView](https://adgv.codeplex.com) and the [Objectlistview](http://teamjohnston.net/blog/category/objectlistview/ "http://teamjohnston.net/blog/category/objectlistview/") implementation of IBindingListView applied to the bound data
- If the data is editable then any enums columns will be combo boxes with the enum as a lookup datasource
- DateTime cells are edited with a [DateTimeEditingControl](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/Controls/DataGridViewDateTimeColumn.cs)
- The contents can exported to Excel or PDF via a [Microsoft.Reporting.WinForms.ReportViewer](http://msdn.microsoft.com/en-us/library/microsoft.reporting.winforms.reportviewer(v=vs.100).aspx) control.
- Option to switch to a [DataGrid](http://msdn.microsoft.com/en-us/library/system.windows.forms.datagrid(v=vs.110).aspx) to navigate to related objects.


### Example


[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839086 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839085)


### Notes

- Clicking a column sorts the current page not the whole enumeration as is normal in paged grids.
- For sorting and filtering to work with non IBindingListView datasources the datasource must be assigned via the methods such as InitialiseAndBindGridDataEditor in which case a[Objectlistview](http://teamjohnston.net/blog/category/objectlistview/ "http://teamjohnston.net/blog/category/objectlistview/") will be created to provide those capabilities.


### Where used

- [Enumerable Debugger Visualizer for Visual Studio](EnumerableDebugVisualizer) that displays any registered IEnumerable object in this grid
- As a [LINQPad Custom Visualizers](LINQPadCustomVisualizer) to show data in the [LINQPad](http://www.linqpad.net/) output panel
- [HierarchyEditor](LINQPadHierarchyEditor), based on the DataTreeView, for displaying and editing[Adjacency List](http://articles.sitepoint.com/article/hierarchical-data-database) (self referencing) data. ([Available in LINQPad](LINQPadCustomVisualizer) )
- [Entity Browser](EntityDataBrowser) to browse and edit[LLBLGen Pro](http://www.llblgen.com/) entities from a database. ([Available in LINQPad](LINQPadCustomVisualizer) )
- [Object Inspector](ObjectInspector) for browsing the properties of an object and any objects it references. ([Available in LINQPad](LINQPadCustomVisualizer) )
- [QueryRunner](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.1/AW.Winforms.Helpers/QueryRunner/QueryRunner.cs). A query runner user control (poor man's version of[LINQPad](http://www.linqpad.net/)).


### To do

- Make it sort the whole enumeration rather than just the current page


