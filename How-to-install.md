Ocelot is designed to work with ASP.NET core only and is currently 
built to netcoreapp1.1 [this](https://docs.microsoft.com/en-us/dotnet/articles/standard/library) documentation may prove helpful when working out if Ocelot would be suitable for you.

## Usages

### NuGet package

Install Ocelot and it's dependecies using nuget. You will need to create a netcoreapp1.1 projct and bring the package into it. Then follow the [[Startup]] and [[Configuration]] sections
to get up and running.

`Install-Package Ocelot`

All versions can be found [here](https://www.nuget.org/packages/Ocelot/)

### Binaries

Coming soon...

### Building Ocelot yourself

* You'll generally want to run the `./build.ps1` script. This will compile, run unit and acceptance tests and build the output packages locally. Output will got to the `./artifacts` directory.
* You can view the current commit's [SemVer](http://semver.org/) build information by running `./version.ps1`.
* The other `./*.ps1` scripts perform subsets of the build process, if you don't want to run the full build.
* The release process works best with GitFlow branching; this allows us to publish every development commit to an unstable feed with a unique SemVer version, and then choose when to release to a stable feed.
