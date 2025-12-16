# Overview
How does the [FSD Summary](https://ace.jlab.org/dtm/reports/fsd-summary) report determine a single Cause for a trip?    Read on!

When the Fast Shutdown System (FSD) trips, there may be multiple FSD Nodes flagged as currently in the faulted state.  Before we reset the system, the FSD Logger daemon records the timestamp of the trip and along with all nodes currently flagged as faulted into an Oracle relational database.

DTM assigns a single cause to each trip, even though there often are multiple FSD Nodes involved.  A set of rules provided by Jay B. is used to find the root cause.  

The CEBAF Element Database (CED) has information on each FSD Node that is embedded in the raw FSD data.

The FSD Summary report uses this data.  It should be noted that the `Trips` tab in DTM can be used to view/download the raw FSD data (plus the computed root cause).

# Root Cause Rules
The rules are:

1. If there is zero nodes or if map to CED fails, use "Unknown/Missing".  This is either Phantom trip or misconfiguration in CED
1. If there is just a single node in the trip, then the cause is set to the CED FSD Node "HCO Category" field
1. If there are multiple nodes, but at least one is an RF node, then the cause is RF.
   - If RF, then we further examine to see if just C25/C50 OR just C75/C100 nodes OR just Cryomodule nodes
1. Otherwise, we have multiple, so then, first one wins (last one in code):
   - If CED types include both `VDiagKicker` and `HDiagKicker`, then cause = `Magnets`
   - If CED name includes `IARAD00`, then cause = `Hall`
   - If CED types includes either `Target` or `Hall` then cause = `Hall`

There are some additional rules for transforming the CED provided HCO System name into something more specific.  For example, If HCO System reads "Safety Systems", that is assigned the root cause, the rules say to further refine to one of "MPS (BLM)", "MPS (IC)", "MPS (BCM/BLA)", or "MPS (Multi/Other)" based on CED Type.

The rules can be examined in code here: [FsdRootCauseLogic.java](https://github.com/JeffersonLab/dtm/blob/c4bc42a9b7e17d72c2dc3ee3f7714ba9cd7da0ec/src/main/java/org/jlab/dtm/business/util/FsdRootCauseLogic.java#L62-L231)

## Trip Data Format
The raw trip data recorded by the FSD Logger is organized into one record per trip, with each trip having a relation (SQL Join) to zero or more Fault records (node and channel), and each Fault has zero or more Device records on the node/channel.

The Database schema is defined here: [Oracle FSD DDL](https://github.com/JeffersonLab/dtm/blob/c4bc42a9b7e17d72c2dc3ee3f7714ba9cd7da0ec/container/oracle/initdb.d/02_ddl.sql#L219-L258)
