# 0.2.1 [WIP]
_x/09/2021_
* Advanced logging system.
  * Multi-level logging (5 level currently).
  * Logging can be enabled for certain functions using csv `file::function` format after `-v` option. `-v` can be nested or level number can be used (eg. `-vvv` or `-v3`). -DDISABLE_LOGGING during compilation can be used to completely remove logging, which might be useful for faster processing.
  * Logging info has been added to functions for debugging.

# 0.2.0
_21/08/2021_
* Text parsing.
* Ebel parsing.
* Basic text engine (Jenn) with only text pass.
* Interpreter with only stdout output.