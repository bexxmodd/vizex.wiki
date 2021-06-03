# Release History

- _v2.0.4:_
        * Refactored `vizexdf` as a multi-threaded module which gave immense performance improvements on larger directory sizes

- _v2.0.3:_
	- Made size prints SI-compatible (e.g. **kB**, **MB**, **GB**, etc.)
	- Bug fixed when directory size was returning as 0 when some of the symlinks were broken
	- Added `--tree` (`-t` for short) command to `vizexdf` which allows you to print directory tree for selected levels of child directories
	- Updated tools, files, `viztree` tests
	- Small refactoring and typo corrections

- _v2.0.2:_
	- Performance optimization. Runtime is reduced by ~250%
	- When program has no access to the folder it prints on the terminal instead of raising error

- _v1.9.9:_
	- Added `vizexdf` which prints directory data in style
	- Added alias `-l` option to save edited line as alias for a command
	- New logo
	- Refactoring and more explicit docstrings
	
- _v1.5.3:_
	- Added battery information  display
	- Now you can save output in csv or json formats
	- Small bug corrections
	- Updated --help info

- _v1.3.5:_
	- Major refactoring
	- Now charts can print string data
	- Options class is separated with all the correct getters and setters
	
- _v1.3.2:_
	- Refactored module disks.py
	- Unit Tests created
	- Set up the color for all the text
	- Updated docstrings

- _v1.1.0:_
	- Displayes media and network partitions
	- Print all the partitions with `--every` cmd
	- Print additional (fstype and mount point) with `--details`