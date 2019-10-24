SURF and many other firmware repositories will soon transition to using proper VHDL libraries. This explainer will help you refactor your code for this change.

## About VHDL Libraries
The VHDL language allows modules to be grouped into "library" namespaces. This is similar to the namespace/package features  found in every modern software language (C++, Python, etc). VHDL libraries prevent naming conflicts between modules from different codebases.

For a long time, we have been punting on proper VHDL library use and instead dropping everything in the default `work` namespace. This is becoming a problem as some of our projects use code from CERN that also has modules with names like: `Synchronizer`, etc.

An upcoming release of SURF will finally fix this by placing all SURF modules and packages in a `surf` VHDL library. This is implemented in the VHDL code itself as well as the Ruckus TCL scripts that build Vivado projects.