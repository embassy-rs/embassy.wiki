Embassy is a complex project, and as such has a test bench that runs online and offline tests to prevent regressions.
However, tests currently do not cover all functionality and as such regressions may occur. Functionality may not be
otherwise implemented or even run on the chip you are targeting. To verify the functionality that you need:

1. Find an example for your chip that matches what you are targeting.
2. If the example works on the latest git, you're done.
3. If the example does not work, click on 'blame' on the github page to find the commit when it was checked in.
4. Use git-bisect to find the commit that broke the example.
5. File a bug report with the commit that broke the example and other relevant details.