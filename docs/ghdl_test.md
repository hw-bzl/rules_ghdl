<!-- Generated with Stardoc: http://skydoc.bazel.build -->

Public entry point for `ghdl_test`.

<a id="ghdl_test"></a>

## ghdl_test

<pre>
load("@rules_ghdl//ghdl:ghdl_test.bzl", "ghdl_test")

ghdl_test(<a href="#ghdl_test-name">name</a>, <a href="#ghdl_test-srcs">srcs</a>, <a href="#ghdl_test-deps">deps</a>, <a href="#ghdl_test-standard">standard</a>, <a href="#ghdl_test-args">args</a>, <a href="#ghdl_test-entity">entity</a>, <a href="#ghdl_test-entities">entities</a>)
</pre>

Defines a GHDL VHDL test target.

**PARAMETERS**


| Name  | Description | Default Value |
| :------------- | :------------- | :------------- |
| <a id="ghdl_test-name"></a>name |  The name of the `test_suite` wrapping one test per entity.   |  none |
| <a id="ghdl_test-srcs"></a>srcs |  The VHDL sources to analyze.   |  none |
| <a id="ghdl_test-deps"></a>deps |  `ghdl_analyze` libraries the sources depend on.   |  `[]` |
| <a id="ghdl_test-standard"></a>standard |  The VHDL standard string (e.g. '08').   |  `"08"` |
| <a id="ghdl_test-args"></a>args |  Extra arguments passed to GHDL when running each entity.   |  `[]` |
| <a id="ghdl_test-entity"></a>entity |  A single entity to elaborate and run.   |  `None` |
| <a id="ghdl_test-entities"></a>entities |  Additional entities to elaborate and run.   |  `[]` |


