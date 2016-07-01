## Global Configuration
1. Go to Jenkins global configuration page (_/configure_)
1. Locate **Automate Website** configuration section
1. Enter your account credentials
1. Fetch account projects by clicking `Synchronize Projects`
1. Save Jenkins global configuration

## Project Configuration
1. Create or open existing project configuration (/job/\<job name\>/configure)
1. Add **Automate Website Execution** build step
1. Select desired project
1. Select desired scenario
1. Save project configuration

## Build Environment Parameter Delegation
Any available build environment parameter prefixed with _automate.website.context._ are forwarded to the job execution context, e.g. _automate.website.context.url_.

Build environment parameters may be defined using parameterized build feature or defined statically inside the build configuration.

## Project Build Execution
After triggering of the project execution you should be able to find **Automate Website Execution** information inside the build log:

```
[INFO]: Creating jobs for selected scenarios [<scenario id>] ...
[INFO]: Checking job statuses ...
[INFO]: Jobs execution completed.
[INFO]: Wikipedia – Main Page job execution succeeded (https://automate.website/app/job/<scenario id>).
Build step 'Automate Website Execution' changed build result to SUCCESS
Finished: SUCCESS
```
