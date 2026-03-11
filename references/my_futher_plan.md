# Research Timeline (March 2026 – August 2028)

## March 2026 – December 2026  
### Extension and Refinement of the Parallelized Reconstruction Pipeline

During this period, the research will focus on extending the current implementation toward a **comprehensive parallelized reconstruction framework**. Building on the existing case study results, the reconstruction workflow will be further structured into modular computational components with clearly defined data dependencies.

Key reconstruction stages will be examined and improved to enable more effective parallel execution, including:

- feature detection and image matching  
- camera pose estimation and bundle adjustment  
- dense depth estimation or multi-view stereo reconstruction  
- point cloud fusion and surface reconstruction  

Additional work will focus on improving the coordination between these modules to ensure efficient workflow execution and stable reconstruction outputs.

Experimental evaluations will analyze the reduction in **end-to-end processing time** achieved through parallel processing while verifying that geometric accuracy and spatial consistency are preserved.

The outcomes of this phase are expected to include:

- a refined parallelized reconstruction pipeline  
- experimental evaluation of computational efficiency improvements  
- preparation of the first research publication related to **RQ1**.

---

## January 2027 – September 2027  
### Robust Reconstruction Across Heterogeneous Geographic Environments

The second major research stage will focus on improving the **robustness and reliability of the reconstruction pipeline across diverse geographic environments**.

A heterogeneous dataset will be assembled representing different landscape types and acquisition conditions, including urban environments, natural terrain, vegetation-dominated areas, and scenes with varying image texture and illumination conditions.

The reconstruction pipeline will be enhanced with mechanisms designed to improve performance across these environments, including:

- adaptive feature matching approaches  
- robust geometric estimation and outlier filtering  
- multi-scale reconstruction strategies  
- methods to maintain spatial consistency across reconstruction regions

Experimental analysis will evaluate reconstruction performance across the dataset using metrics such as positional accuracy, reconstruction completeness, and surface noise characteristics.

The outcomes of this phase will contribute to **RQ2**, demonstrating that the reconstruction framework can operate reliably across heterogeneous geographic contexts.

This stage is also expected to produce a **second research publication** focusing on reconstruction robustness.

---

## October 2027 – March 2028  
### Autonomous Reconstruction Workflow

The third stage of the research will focus on improving the **operational autonomy of the reconstruction pipeline**.

Many reconstruction systems require manual parameter configuration and expert supervision. To address this limitation, the proposed framework will incorporate mechanisms that allow the pipeline to automatically configure processing parameters based on characteristics of the input dataset.

Research activities will include the development of methods for:

- automatic estimation of reconstruction parameters  
- adaptive selection of reconstruction strategies  
- automated monitoring of reconstruction quality  
- detection and correction of reconstruction failures during processing

Through these developments, the reconstruction system will be capable of operating with **minimal operator intervention while maintaining reliable reconstruction results**.

This phase addresses **RQ3** and is expected to produce a **third research publication** focusing on autonomous reconstruction systems.

---

## April 2028 – August 2028  
### GIS Validation and Thesis Completion

The final stage of the research will focus on evaluating the suitability of the reconstruction outputs for **downstream GIS analysis**.

The reconstructed 3D datasets will be analyzed in the context of typical GIS tasks such as:

- terrain modelling and digital surface model generation  
- volumetric analysis  
- spatial feature extraction  
- environmental and spatial monitoring applications

Evaluation will focus on the geometric accuracy, spatial consistency, and compatibility of the generated data with GIS systems.

During this period, the results of the research will be consolidated into the final doctoral thesis, including documentation of the proposed framework, experimental evaluations, and contributions to geospatial computing.

The thesis writing, revisions, and final submission will be completed before the planned **graduation in August 2028**.

---

# Timeline Summary

| Period | Research Focus | Research Question |
|------|------|------|
| Mar 2026 – Dec 2026 | Extension of parallelized reconstruction pipeline | RQ1 |
| Jan 2027 – Sep 2027 | Robust reconstruction across heterogeneous environments | RQ2 |
| Oct 2027 – Mar 2028 | Autonomous reconstruction workflow | RQ3 |
| Apr 2028 – Aug 2028 | GIS validation and thesis completion | PRQ |