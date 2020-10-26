_Pending Benchmarks_

**It is important to right away state that these results will only apply to the case when the SSBO is filled in by the CPU and NOT a result of GPU write operations, such as SSBOs containing data for culling, skinning, light classification, A-Buffer, etc.**

**GPU to GPU SSBOs should use Device (GPU) not Host (CPU) memory as a rule, however it may (or may not) be beneficial for the buffer to have the coherent and/or persistent flag, set.**

**The CPU updated SSBO is applicable for when you have data for large skinning matrices, animation data, scenegraph node transformations, per-instance data for instanced draws, etc. which are too big to fit in UBOs or are accessed in a non "dynamically uniform" fashion which could lead to constant waterfalling.**

# What we did

# TL;DR

# Testing Methodology

Link to repo example

# Assumptions and Target Use Case Scenario

# Results

# Conclusion