Checklist for making new Safir SDK Core releases.

1. Update CHANGES.txt
1. Update VERSION.txt
1. Update build/packaging/debian/changelog
1. Update README.txt with distro versions, if needed.
1. Create git tag and push it
1. Go to github and add information about the release (under releases), using information from CHANGES.txt.
1. Run tag build in Jenkins (see All view)
1. Upload binaries to the github release page.
1. Upload source code to the github release page. (the auto-generated archives do not contain submodules)
1. Update [[Software versions used for build and test]]
1. If necessary, upload new into the gh-pages branch of the "doc" repo, and update the start page accordingly.
1. Tell people about it! Announce on G+!
