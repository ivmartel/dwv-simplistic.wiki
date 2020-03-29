Welcome to the dwv-simplistic wiki!

For now the wiki is used to store unordered notes...

## Build
The project is set to build to the trunk folder on the gh-pages branch.

Prepare:
1. checkout the `master` branch
1. in `package.json`, update the version number
1. in `service-worker.js`, update the version number
1. commit and push (`master`branch)

Create build and publish:
1. checkout the `gh-pages` branch
1. copy the `demo/trunk` folder of the gh-pages branch to the `demo/stable` folder
1. commit and push (`gh-pages` branch)
1. test the live stable demo
1. create a github release with a tag equal to the version and the zipped 'demo/stable' folder as asset

Post steps:
1. checkout the `master` branch
1. in `package.json`, update the version number
1. in `service-worker.js`, update the version number
1. commit and push (`master`branch)