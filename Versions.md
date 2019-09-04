The most current release can always be found at `cellprofiler/distributed-cellprofiler` Current version is 1.2.0.  Our current tag system is dcpversion_CellProfilerversion, e.g. 1.2.0_3.1.8

Previous release versions can be accessed at `bethcimini/distributed-cellprofiler:versionnumber`

---

# Version History

## 1.1.0 - Released 20170217, Updated 20170221 (bugfixes)

* Changes in this release:

    * Added the `output_structure` variable to the job file, which allows you to structure the output folders created by DCP (ie `Plate/Well-Site` rather than `Plate-Well-Site`).  Job files lacking this variable will still default to the previous settings (hyphenating all Metadata items in order they are presented in the Metadata grouping).  
    * Added support for creating the list of groups via `cellprofiler --print-groups`- see [this issue](https://github.com/CellProfiler/Distributed-CellProfiler/issues/52) for example and discussion.  Groups listed in this way MUST use the `output_structure` variable to state their desired folder structure or an error will be returned.

## 1.0.0 - Version as of 20170213