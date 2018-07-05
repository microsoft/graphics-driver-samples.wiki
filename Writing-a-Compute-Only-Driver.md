# Introduction

Microsoft is actively working on the Microsoft Compute Driver Model (MCDM), a new driver model that will be used instead of the Windows Display Driver Model (WDDM) to allow our silicon partners to provide drivers for hardware capable of compute only workloads.  The MCDM is currently being defined and a release date has not been set.  It is hoped that the MCDM will be released sometime in 2019.

Prior to the release of the MCDM, our silicon partners can begin work towards a MCDM driver by writing a compute only driver but using WDDM 2.3+.  A compute only driver written using WDDM 2.3+ can be made to be work well with compute only workloads but will not be generally well behaved under all circumstances and thus is not viable for general public release.  What follows is a general description of how to construct such a driver.

