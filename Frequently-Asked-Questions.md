## Minimum Requirements to run SMARTS

Depending on the complexity of your scenarios, the requirements on your system will vary.

We have users successfully running SMARTS on their Macbooks, while others are running SMARTS on beefy servers with 64 CPU's.

We recommend having a decent GPU if you are training an Agent that makes use of observation's depending on the rendering pipeline such as `TopDownRGB`, `OGM` or `DriveableGridMap`.

## Supported Python Versions

✗ >=3.5  
✗ 3.6  
✓ 3.7  
✓✗ 3.8 (works but not officially supported)  
✗ 3.9 (core may work but some features are missing)  
  
SMARTS currently runs best on 3.7 and can also works on 3.8 a bit of effort(we will be moving to fully support it soon.) We have officially dropped support for versions of python <=3.6 however it may be possible to get SMARTS to work on 3.6 with some effort. 3.9 is not yet supported due to libraries like `ray` not having a distribution for 3.9 yet.

