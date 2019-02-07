
* XProc 3.0: All validation steps will get a `report` output port
* In 1.0, the RNG/RNC and XSD validation steps did not have a report port yet. (You needed to catch the error output, which then consisted of a `c:errors` document with `c:error` elements.)
* Matthieu Ricaud-Dussarget proposed a [unified report format](https://github.com/xproc/3.0-steps/issues/15) that we slightly modified (and are still modifying).
* The error report format can be specified by the pipeline author as a parameter. So for Schematron, it will be possible to either receive SVRL or XVRL
* There will be XSLT (probably in this repo) to create XVRL from SVRL
* JSON validation should be supported
* Multiple error locator syntaxes (all SVRL XPaths, maybe JSON Pointer or JSON Path for JSON)
* There should be an alternative JSON serialization for XVRL
* Other features:
  * fixed severity vocabulary (info, warning, error, fatal-error)
  * Flexible error categorizations
  * Simple templating mechanism for later binding of computed values that are the same for each localization

Your favorite feature?

Open questions:

* Is the namespace `http://www.xproc.org/ns/xvrl` ok? It is not intended as an XProc-only format after all.
