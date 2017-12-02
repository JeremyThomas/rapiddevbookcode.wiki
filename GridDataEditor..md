
GridDataEditor is a essentially a paged [DataGridView](http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx "http://msdn.microsoft.com/en-us/library/system.windows.forms.datagridview.aspx"), implemented as a [UserControl](http://msdn.microsoft.com/en-us/library/system.windows.forms.usercontrol.aspx) containing an [ADGV.AdvancedDataGridView](https://adgv.codeplex.com) and two[BindingNavigator](http://msdn.microsoft.com/en-us/library/b9y7cz6d.aspx "http://msdn.microsoft.com/en-us/library/b9y7cz6d.aspx")’s, one for the data and one for the pages.

It is used by the
- [Enumerable Debugger Visualizer](EnumerableDebugVisualizer&referringTitle=Documentation "Enumerable Debugger Visualizer")
- [HierarchyEditor](http://rapiddevbookcode.codeplex.com/LINQPadHierarchyEditor&referringTitle=LINQPad) for displaying and editing[Adjacency List](http://articles.sitepoint.com/article/hierarchical-data-database)(self referencing) data.
- Enumerable [DataEditor](http://rapiddevbookcode.codeplex.com/LINQPadDataEditor&referringTitle=LINQPad) for editing and persisting the results of a LINQ query or any Enumerable.
- [Custom Visualizer](LINQPadCustomVisualizer) for editing and persisting the results of a LINQ query or any other Enumerable.



Example



[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839086 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=RapidDevBookCode&DownloadId=839085)







If the data is editable then any enums columns will be combo boxes with the enum as a datasource



The contents of the DataEditor can also copied to the clipboard as CSV or exported to Excel or PDF via a[Microsoft.Reporting.WinForms.ReportViewer](http://msdn.microsoft.com/en-us/library/microsoft.reporting.winforms.reportviewer(v=vs.100).aspx) control.


