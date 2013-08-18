Welcome to the rethinkdb-net wiki!

Not much here that's useful, yet! :-)


### Release Process Notes

So that I don't forget to do anything when releasing new versions of rethinkdb-net:

* Update version number in AssemblyInfo.cs in rethinkdb-net and rethinkdb-net-test projects.
* Update version number in rethinkdb-net.nuspec file.
* Update RELEASE-NOTES.md with important changes since the last tagged version. (see: https://raw.github.com/SignalR/SignalR/master/ReleaseNotes.md for good release notes format)
* Update &lt;releaseNotes> in rethinkdb-net.nuspec. (not clear on how detailed this should be, but at least include which version(s) of rethinkdb DB this release is compatible with).
* Build, **in release configuration**.
* In root of repository: NuGet.exe pack
* Commit all the file changes for the new version: git commit -a -m "..."
* git push
* git tag vX.Y.Z.0
* git push --tags
* Update release information on GitHub w/ subset of release notes relevant to the tag (https://github.com/mfenniak/rethinkdb-net/releases)
* Add .nupkg file to GitHub release.
* Upload .nupkg file to https://nuget.org/packages/upload
