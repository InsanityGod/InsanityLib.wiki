# Warning this library is currently undergoing a major refactor (version 2.x)

## Welcome to the InsanityLib wiki!
The purpose of this library is simplify, generalize and centralize logic.
(because some things can only be done once, like EnumExtension)

## Dependency
Depending on the feature the actual library may be required as a hard dependency:
- [Hard Dependency] (requires InsanityLib present to work)
- [Soft Dependency] (basic functionality will work regardless but full functionallity requires InsanityLib present)
- [No Dependency] (works entirely without InsanityLib present)

## Usage / Setup
To use the library you will first need to add the following to the csproj file:

___Note: TODO create full template___
```xml
<!-- InsanityLib Minimal Template Start -->

<PropertyGroup>
	<!-- Path to your ModInfo file -->
	<ModInfoFile>modinfo.json</ModInfoFile>

	<!-- Enables the generation of the xml documentation file (used by some InsanityLib features) -->
	<GenerateDocumentationFile>True</GenerateDocumentationFile>
</PropertyGroup>

<Target Name="ReadModInfo" BeforeTargets="BeforeBuild">

	<!-- Read mod id -->
	<JsonPeek ContentPath="$(ModInfoFile)" Query="$.modid">
		<Output TaskParameter="Result" PropertyName="ModIDFromJson" />
	</JsonPeek>

	<!-- Read InsanityLib Dependency -->
	<JsonPeek ContentPath="$(ModInfoFile)" Query="$.dependencies.insanitylib" Empty="$empty">
		<Output TaskParameter="Result" PropertyName="HasHardInsanityLibDependency" />
	</JsonPeek>

	<!-- Set all relevant properties -->
	<PropertyGroup>
		<ModID>$(ModIDFromJson)</ModID>
		<HasInsanityLibDependency>$(HasHardInsanityLibDependency)</HasInsanityLibDependency>
	</PropertyGroup>
</Target>

<ItemGroup>
	<CompilerVisibleProperty Include="ModID" />
	<CompilerVisibleProperty Include="HasInsanityLibDependency" />
</ItemGroup>

<ItemGroup>
	<PackageReference Include="TheInsanityGod.VintageStory.InsanityLib" Version="2.0.0" PrivateAssets="All" />
	<PackageReference Include="JsonPeek" Version="1.2.0" />
</ItemGroup>
<!-- InsanityLib Minimal Template End -->
```

Afterwards you should make your ModSystem class partial and call the generated methods:
- `AutoSetup` in `StartPre`
- `AutoAssetsLoaded` in `AssetsLoaded`
- `AutoDispose` in `Dispose`

### Planned Features
