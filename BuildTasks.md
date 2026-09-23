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

**Beware:** if you are using this with CakeBuild you will probably need to fix its weird copy logic.
(otherwise cakebuild might just ignore the actual output and copy over the source files directly)

<img width="1184" height="421" alt="image" src="https://github.com/user-attachments/assets/9817a48a-b1d5-4573-b8e7-3fd3229bf3fd" />
