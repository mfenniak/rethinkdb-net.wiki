Welcome to the rethinkdb-net wiki!

### Pages

* [JSON.NET (Newtonsoft) serialization engine](https://github.com/mfenniak/rethinkdb-net/wiki/Newtonsoft-Serialization)

### Release Process Notes

So that I don't forget to do anything when releasing new versions of rethinkdb-net:

* Update version number in AssemblyInfo.cs in:
  * rethinkdb-net
  * rethinkdb-net-test
  * rethinkdb-net-newtonsoft
  * rethinkdb-net-newtonsoft-test
* Update version number in:
  * rethinkdb-net.nuspec
  * rethinkdb-net-newtonsoft.nuspec (**AND rethinkdb-net dependency version number!**)
* Update RELEASE-NOTES.md with important changes since the last tagged version. (see: https://raw.github.com/SignalR/SignalR/master/ReleaseNotes.md for good release notes format)
  * Include new version number and date
* Update &lt;releaseNotes> in rethinkdb-net.nuspec. (not clear on how detailed this should be, but at least include which version(s) of rethinkdb DB this release is compatible with).
* Build, **in release configuration**.
  * xbuild /p:Configuration=Release rethinkdb-net.sln
* In root of repository, run NuGet to pack releases:
  * mono ~/bin/NuGet.exe pack rethinkdb-net.nuspec
  * mono ~/bin/NuGet.exe pack rethinkdb-net-newtonsoft.nuspec
* Commit all the file changes for the new version: git commit -a -m "..."
* git push
* git tag vX.Y.Z.0
* git push --tags
* Update release information on GitHub w/ subset of release notes relevant to the tag (https://github.com/mfenniak/rethinkdb-net/releases)
* Add .nupkg files to GitHub release.
* Upload .nupkg files to https://nuget.org/packages/upload