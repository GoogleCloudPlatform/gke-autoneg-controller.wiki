# Preparing a release

1. Bump version number (format: x.x.x) in main.go and README.md.
1. Run `VERSION=x.x.x make autoneg-manifests`, and replace the Google header in `deploy/autoneg.yaml`
1. Run `VERSION=x.x.x make release-push` to build the new image and push to github's registry
1. Commit to master
1. Make github release, with version **v**x.x.x pointing to the master commit
1. Bump version in main.go to x.x.(x+1)-dev
1. Commit to master