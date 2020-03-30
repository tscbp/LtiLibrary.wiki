### Create nuget packages
`C:\Projects\git\LtiLibrary>dotnet pack LtiLibrary.NetCore.sln -c Release`

### Install Azure Artifacts Credential Provider
See here: https://github.com/Microsoft/artifacts-credprovider

### Push Packages
// Nuget package manager command line for netcore pushing - note, also will require a step to get authentication set up, add --interactive flag if first attempt fails due to auth

`dotnet nuget push src\LtiLibrary.AspNetCore\bin\Release\LtiLibrary.AspNetCore.3.6.1.nupkg -s https://techsmith.pkgs.visualstudio.com/_packaging/TechSmithVSTS/nuget/v3/index.json -k BP --interactive`

`dotnet nuget push src\LtiLibrary.NetCore\bin\Release\LtiLibrary.NetCore.3.6.1.nupkg -s https://techsmith.pkgs.visualstudio.com/_packaging/TechSmithVSTS/nuget/v3/index.json -k BP --interactive`