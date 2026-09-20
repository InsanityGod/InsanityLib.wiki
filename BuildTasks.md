## [MinifyJson](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib.BuildTasks/MinifyJson.cs)

A build task that will automatically minimize the JSON file output by stripping all the white spaces.
(you'd be surprised how much space this can save when dealing with large shape files...)

### Example

You simply need to specify the paths ([when paths are specified it will automatically run the task](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib.BuildTasks/build/InsanityLib.BuildTasks.targets))
```xml
<PropertyGroup>
	<JsonMinifierPaths>assets\*\shapes\**\*.json</JsonMinifierPaths>
</PropertyGroup>
```