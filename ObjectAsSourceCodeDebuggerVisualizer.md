
The **Object-as-Source-Code Debugger Visualizer** is a Debugger Visualizer that displays C# source code that will generate the .Net object chosen in the debugger. In other words: It will serialize the object as C# source text.
Its main purpose is to generate an object graph for input into a unit test. The specific use case it was made for is testing code that processed the results of a[LLBLGen Pro](http://www.llblgen.com/) LINQ query.
It is essentially a Debugger Visualizer wrapper around a modified version of [https://github.com/jefflomax/csharp-object-to-object-literal](https://github.com/jefflomax/csharp-object-to-object-literal)


## Installation


Download x or y, you will be presented with this install screen:



[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=rapiddevbookcode&DownloadId=1574965 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=rapiddevbookcode&DownloadId=1574964)



You may need to run it as admin to install for all users.
As well as this [Debugger Visualizer for Visual Studio](http://msdn.microsoft.com/en-us/library/zayyhzts(v=vs.120).aspx) the source code generation functionality is exposed in the[GridDataEditor](GridDataEditor) and hence available in any tools that uses it such as the[LLBLGen Pro LINQPad Driver](LLBL4linqpad.html) and [LLBLGen Entity Browser](LLBLGen%20Entity%20Browser)


## Similar Tools

- [https://github.com/jefflomax/csharp-object-to-object-literal](https://github.com/jefflomax/csharp-object-to-object-literal) emit a C# object literal constructor for a NHibernate object (graph) in memory. (Which this is based on).
- [CarbonCopy in the Visual Studio Gallery for VS2013](https://visualstudiogallery.msdn.microsoft.com/52d49c26-6e9f-4347-b1d3-b70a2a6b973d) Source[http://jmethot79.github.io/CarbonCopy/](http://jmethot79.github.io/CarbonCopy/) Currently VB.Net only.
- [Object Exporter in the Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/c6a21c68-f815-4895-999f-cd0885d8774f)



At the time I wrote this tool, late 2014, none of these other tools did quite what I needed.


## Using the Source Code Generation API


The class is here [CSharpSerializer.cs](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL), the method to call is CSharpSerializer.SerializeToCSharp, unit tests are here[CSharpSerializerTests.cs](https://rapiddevbookcode.codeplex.com/SourceControl/latest#LLBL Pro v4.2/AW.Test/CSharpSerializerTests.cs)



Example calling from [LINQPad](http://www.linqpad.net/) using the [LLBLGen Pro LINQPad Driver](LLBL4linqpad.html) against the Northwind DB.



Customer.PrefetchOrders().ToEntityCollection2().SerializeToCSharp(OutputFormat.LinqpadProgram,"Fields,EntityFactoryToUse,Picture")



which creates code like this:



// Object Literal
// Globally Excluded Properties:
//  Fields,EntityFactoryToUse,Picture
void Main()
{
  ResultContainer.Result().Dump();
}
public static class ResultContainer
{
public  static object Result() 
{
var entityCollection9082615 = new EntityCollection<CustomerEntity>
{
new CustomerEntity
  {
    Address = "Obere Str. 57",
    City = "Berlin",



…







which is runnable in [LINQPad](http://www.linqpad.net/)


