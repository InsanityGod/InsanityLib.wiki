# Documentation File
A multitude of features require / support using the [XML documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/), **this document is exported by default on newer package versions, on older versions you will need to set it manually:**.

![image](https://github.com/user-attachments/assets/b7a7b19d-7724-4ded-9269-c791c8bf3877)


Or if you prefer manually editing the csproj file:
```xml
<PropertyGroup>
	<GenerateDocumentationFile>True</GenerateDocumentationFile>
</PropertyGroup>
```