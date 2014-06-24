Intern is designed to easily integrate with the [TeamCity](http://www.jetbrains.com/teamcity/) continuous integration service. There are two primary ways that Intern can be integrated with a TeamCity project: either by adding a new build configuration that is chained using a post-build trigger, or by adding additional build steps to an existing build configuration. A change to your Intern configuration to use the `teamcity` reporter is also recommended for maximum integration.

## Intern as an additional build step

1. Go to the project that you want to add Intern to and click “Edit Project Settings” at the top-right.
1. In the left-hand menu, click “General Settings”.
1. Under “Build Configurations”, click “Edit” on the existing build configuration you want to add Intern to.
1. In the left-hand menu, click “Build Steps”.
1. Click “Add build step”.
1. Select “Command Line” from the “Runner type” drop-down.
1. Enter a name like “Run Intern” as the step name.
1. Select “Custom Script” from the “Run” drop-down.
1. Under “Custom script”, enter the command you want to use to run Intern. See the [[Running Intern]] section for possible commands.
1. Click “Save”.

## Intern as a separate build configuration

1. Go to the project that you want to add Intern to and click “Edit Project Settings” at the top-right.
1. In the left-hand menu, click “General Settings”.
1. Under “Build Configurations”, click “Create build configuration”.
1. Enter a name like “Intern” as the build configuration name.
1. Click “Save”.
1. In the left-hand menu, click “Build Steps”.
1. Click “Add build step”.
1. Select “Command Line” from the “Runner type” drop-down.
1. Enter a name like “Run Intern” as the step name.
1. Select “Custom Script” from the “Run” drop-down.
1. Under “Custom script”, enter the command you want to use to run Intern. See the [[Running Intern]] section for possible commands.
1. Click “Save”.
1. Go back to the settings page for the project.
1. In the left-hand menu, click “General Settings”.
1. Click “Edit” on the build configuration you want to trigger Intern from.
1. In the left-hand menu, click “Triggers”.
1. Click “Add new trigger”.
1. Choose “Finish Build Trigger” from the drop-down.
1. Under “Build configuration”, choose the Intern build configuration that was just created.
1. Check “Trigger after successful build only”.
1. Click “Save”.

## Intern configuration

For best integration with TeamCity, Intern comes with a special reporter that outputs data in [TeamCity format](http://confluence.jetbrains.com/display/TCD8/Build+Script+Interaction+with+TeamCity). To activate this reporter, you can either add `reporters=teamcity` to the command you use to run Intern, or you can put `reporters: [ 'teamcity' ]` in your Intern configuration file.
