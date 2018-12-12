TreeSlicer is a tool that is used to access dates/times along a tree in the BEAST2 XML file. A TreeSlicer object always measures the time between the most-recent sample in a tree (the "present") and specific points on a tree. These can be input as specific anchor times (the tMRCA or the oldest sample of a tree) or as dates. TreeSlicer can also divide (slice) the time between an anchor time and the present into equidistant intervals. In addition, all TreeSlicer objects can be logged either as heights or as dates.

The tool was developed to be used with the BDSKY package and it also works with BDMM (thanks to the similarities between the BDSKY and BDMM interfaces). TreeSlicer is model-independent and can therefore also be used in other contexts - a TreeSlicer object is a RealParameter, so it can be substituted for any real-valued vector in a BEAST2 XML file.

## Examples

1. [Setting the sampling proportion (or sampling rate) to 0 before the first sample was collected, or during periods when no sampling effort was made](TreeSlicer%3A-Example-1).
2. [Setting change-point times for a rate (e.g. reproductive rate or birth-rate) at equally spaced times between the tMRCA and the present](TreeSlicer%3A-Example-2). This avoids a situation where multiple change-point times are placed on the origin branch, which is unidentifiable and leads to bad mixing.
3. [Specifying change-point times for rates as dates, instead of time from the present/origin](TreeSlicer%3A-Example-3). This makes it easier to estimate weekly/monthly/yearly rates or to fix change-point times to the dates of known events.
4. [Estimating change-point times of rates as dates](TreeSlicer%3A-Example-4) (times of major transitions).
5. Estimating the same change-point _**dates**_ over multiple trees, with different most recent sampling dates.
6. Forcing the same change-point _**dates**_ over multiple trees with different most recent sampling dates (hierarchical model).

_Many (but not all) of these examples are possible using only the base BDSKY/BDMM package as well, but with TreeSlicer the XML specification is more straightforward and readable. It also reduces the chance of errors by directly calculating times on a tree, instead of relying on the user to do it (thus separating the _**model**_ from the _**data**_)._