Welcome to the emissary wiki!

# release flow

release should be improved, currently it is as follow :
- merge e.g. pull request
- bump version in package*.json, e.g. : `npm version patch`
- amend commit message with proper formatting
- create a release with tag in Github UI
  > at this stage, release contain repo files
- wait for the Publish workflow to package the files
  > update previously created release to package only the `action.yml` and `dist` folder
- edit the release and publish to github marketplace from UI