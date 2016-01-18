## Global Plugin Configuration
1. Go to Jenkins global configuration page (_/configure_)
2. Locate **Automate Website** configuration section
3. Enter your account credentials
4. Fetch account projects by clicking `Synchronize Projects`
5. Save Jenkins global configuration

## Project Configuration
1. Create or open existing project configuration (/job/<job name>/configure)
2. Add **Automate Website Execution** build step
3. Select desired project
4. Select desired scenario
5. Save project configuration changes

## Project Execution
After triggering of the project execution you should be able to find **Automate Website Execution** information inside the build log:

```
[INFO]: Creating jobs for selected scenarios [55ff42ce60b25f87c0fa706e] ...
[INFO]: Checking job statuses ...
[INFO]: Jobs execution completed.
[INFO]: Wikipedia – Main Page job execution succeeded (https://automate.website/app/job/569d6cf3409eb073b70885ad).
Build step 'Automate Website Execution' changed build result to SUCCESS
Finished: SUCCESS
```
