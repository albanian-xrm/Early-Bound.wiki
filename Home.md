# Introduction
Albanian Early Bound is a tool for [XrmToolBox](http://www.xrmtoolbox.com) that generates Early-Bound Entities using a simple GUI to configure the desired output.

The tool uses `CrmSvcUtil.exe` included in the [Microsoft.CrmSdk.CoreTools](https://www.nuget.org/packages/Microsoft.CrmSdk.CoreTools) NuGet package. 

**Attention!** `CrmSvcUtil.exe` is not included in this tool, you must first download it from NuGet (or any NuGet compatible source, even local folders if you don't have internet connectivity). To download the latest version of `CrmSvcUtil.exe` you can use the *GetCoreTools* Command.

## Configuration Options
The configuration options are exposed on the tool's left panel. This is an example as of version 1.2020.12.1:
![Albanian Early Bound Options](/albanian-xrm/Early-Bound/wiki/images/AlbanianEarlyBound%20Options.png?v1.2020.12.1)

### General
These configurations are global for the tool.
|Configuration|Description|
|-------------|-------------|
|Coupled Relationships|Choosing one relationship also chooses the coupled relationship|
|Cache Metadata|Use the cached metadata during the code generation|
|NuGet Feed|The path of the NuGet feed to use for [Microsoft.CrmSdk.CoreTools](https://www.nuget.org/packages/Microsoft.CrmSdk.CoreTools)|
 
### Organization Options
The organization options are saved per connection, this way you can have different configurations (ex. Different namespace) for different organizations.

|Configuration|Description|
|-------------|-------------|
|Namespace|The generated code Namespace|
|Service Context|The name of the service context (if left empty service context does not get generated)|
|Output|Output path of the generated file|
|Language|The output language CSharp or VB|
|Remove PropertyChanged|If you don't want to use the ServiceContext, then the INotifyPropertyChanging and INotifyPropertyChange Events are only unnecessary overhead|
|Remove Prefix|Remove Publisher prefix from Entities, Attributes and OptionSets|
|Xml Documentation|Generate Xml documentation from metadata description|
|Attribute Constants|Generate attributes as Constants in the class `Fields`|
|Generate Enums|Generate OptionSet enums|
|Generate TwoOptions|Generate Enumerations or Constants for TwoOptions attributes|
|Enum Properties|Generate Enum properties for OptionSet attributes|

### Version
This section shows the version of the dependencies
|Configuration|Description|
|-------------|-------------|
|CoreTools|The Assembly version of CrmSvcUtil.exe|
|Recycable Memory Stream|The Assembly version of Microsoft.IO.RecyclableMemoryStream|
|This Plugin|The current version of the tool|