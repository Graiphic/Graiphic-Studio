# Cluster functions

[All functions](../index.md)

This family contains 11 operations or editor elements and 1 palette folder. Open an entry to review its terminals, types and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [Array To Cluster](conversion/array_to_cluster.md) | Convert a one-dimensional array to a record with a fixed number of fields. Set Cluster Size to specify the number of fields. |
| [Build Cluster](build.md) | Combine the wired values in terminal order to form one record. Each field keeps its own data type. |
| [Build Cluster Array](build_array.md) | Wrap each input in a single-field cluster and return those records as a one-dimensional array. The inputs must share a compatible type. |
| [Bundle](bundle.md) | Constructs an ordered heterogeneous Cluster, or replaces wired ordinal fields of the connected Cluster. References retain their complete type and target; this operation does not read Value. |
| [Bundle By Name](bundle_by_name.md) | Replace selected fields of an existing Cluster; preserve all other fields. Runtime requires aggregate target support. |
| [Cluster Constant](constant.md) | Place a fixed record on the diagram. Configure the fields and their values before connecting the cluster to its consumer. |
| [Cluster Properties](properties.md) | Read a named field from the input cluster. Choose the field before checking the output type. |
| [Cluster To Array](conversion/cluster_to_array.md) | Copy compatible cluster fields into a one-dimensional array in field order. Check that the fields share an element type. |
| [Index &amp; Bundle Cluster Array](index_build_array.md) | Combine elements at the same index across several arrays. Each output record contains one field per input. The shortest array determines the result length. |
| [Unbundle](unbundle.md) | Extracts the ordered fields of a Cluster with their complete types. A reference remains a reference; use Property Value explicitly to read the referenced control. |
| [Unbundle By Name](unbundle_by_name.md) | Select a Cluster field in each extensible row. Missing names break validation. Runtime requires aggregate target support. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Conversion](conversion.md) | Palette icons for Cluster To Array and Array To Cluster. |
