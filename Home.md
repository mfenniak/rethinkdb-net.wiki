Welcome to the rethinkdb-net wiki!

Not much here that's useful, yet! :-)


### Release Process Notes

So that I don't forget to do anything when releasing new versions of rethinkdb-net:

* Update version number in AssemblyInfo.cs in rethinkdb-net and rethinkdb-net-test projects.
* Update version number in rethinkdb-net.nuspec file.
* Build, **in release configuration**.
* In root of repository: NuGet.exe pack
* git tag vX.Y.Z.0
* git push --tags
* Upload .nupkg file to https://nuget.org/packages/upload
