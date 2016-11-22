**This is the [checklist](https://github.com/ceylon/ceylon/wiki/Release-Progress-Template) for the [Release Document](https://github.com/ceylon/ceylon/blob/master/dist/RELEASE.md)**

### Pre-release

 - [ ] Check that all plugin files in `dist/bin/` are up to date
 - [ ] Create release branch (`version-X.Y.Z`)
 - [ ] Apply and push version changes
 - [ ] Run all the tests
 - [ ] Tag the release

### Distribution

 - [ ] Build the release ZIP
 - [ ] Copy the ZIP to the server
 - [ ] Update ceylon/ceylon-debian-repo
 - [ ] Build DEB package
 - [ ] Copy DEB to the server
 - [ ] Create APT repo
 - [ ] Copy APT repo to the server
 - [ ] Update ceylon/ceylon-rpm-repo
 - [ ] Build RPM package
 - [ ] Copy RPM to the server
 - [ ] Create YUM repo
 - [ ] Copy YUM repo to the server

### Docker

 - [ ] Update the ceylon/ceylon images
 - [ ] Update the ceylon/source-runner images
 - [ ] Update the ceylon/s2i-ceylon images

### The Herd

 - [ ] Upload Ceylon to the Herd
 - [ ] Upload the SDK to the Herd
 - [ ] Publish the Herd upload

### Website

 - [ ] Update the website
 - [ ] Remember to update spec including ePub (using pandoc)
 - [ ] Write blog
 - [ ] Publish the website

### GitHub Release Notes

 - [ ] Created Release Notes

### Brew formula

 - [ ] Update Brew formula
 - [ ] Made Pull Request
 - [ ] Brew formula accepted

### SDKMAN

 - [ ] Update the SDKMAN candidate
 - [ ] Announce the SDKMAN candidate

### Openshift

 - [ ] Update ceylon/openshift-cartridge
 - [ ] Update ceylon/ceylon.openshift
 - [ ] Publish ceylon/ceylon.openshift

### Ceylon Swarm

 - [ ] Update Ceylon Swarm
 - [ ] Publish Ceylon Swarm

### Web IDE

 - [ ] Update the Web IDE

### Maven support

 - [ ] Maven repository
 - [ ] Maven plugin

### Release announcements

 - [ ] Announce on Twitter
 - [ ] Announce on G+
 - [ ] Announce on Facebook

### Post-release

 - [ ] Change the milestone for all remaining open issues
 - [ ] Close the milestones on every project
