Pre-Requisites:

* Install [NuGet CLI](https://docs.microsoft.com/en-us/nuget/tools/nuget-exe-cli-reference).

* Make sure you test project is using [NuGet Package References](https://blog.nuget.org/20180409/migrate-packages-config-to-package-reference.html):

    _Right-click_ the _References_ node in _Solution Explorer_ and select _Migrate packages.config to PackageReference�._

* Install NuGet packages

    You need to run the following command, in a temporary folder that can be removed once it is installed, to install both packages in NuGet cache:

    * `nuget install OpenCover`
    * `nuget install ReportGenerator`

* Install [dotnet testx](https://github.com/duanemck/dotnet-testx) 

    `dotnet tool install --global dotnet-testx`

* Enable full PDB generation for all projects you want included in the coverage report (no longer needed for net standard projects):

    _Project->Properties->Build->Advanced->Debugging information_

### Generate Reports

1. Open Powershell/CMD/Git Bash in test project folder.
1. Run `dotnet testx --html --browser`.
1. Or if need to run multiple tests, `dotnet testx --html --browser --discover-projects *tests.csproj` in the solution folder.
1. Optionally, `dotnet watch testx --html` can be used to watch test file changes.


For UI coverage:
https://github.com/ppumkin/PrestoCoverage