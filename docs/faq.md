# Faculty frequently asked questions

### What is QAIC-P-0070?
An academic research prototype investigating suspicious HTTP request detection with classical machine learning and a proposed quantum-enhanced approach. Current implementation is request-level research rather than general malware-file scanning.

### What have we completed?
Primary dataset preparation, multiple classical model experiments, a working local three-website demo, shared backend integration and two reliability diagnostics. The Phase 04A–04E CPU simulator pilot is also complete within one real rotation. The diagnostics and pilot are not production validation.

### Are the websites actually working?
Yes, the three interfaces were verified locally. The public repository contains historical screenshots, not hosted runnable applications. See the [demo guide](demo-guide.md).

### Is an actual trained AI model connected?
Yes. The local demonstration uses an existing classical research model and actual request-event observations. Its output is a research score, not a calibrated probability or a guaranteed attack decision.

### What do the research numbers mean?
The historical development candidate reported 96.55% precision and 39.44% recall. The external study evaluated 130,298 WAF-selected requests; its coverage is agreement with WAF selection, not confirmed attack recall. See the [research summary](research-summary.md).

### Why is quantum machine learning being investigated?
To test whether a compact quantum feature representation can add useful evidence compared with matched classical models. Quantum advantage is a research question, not a demonstrated result.

### Is quantum modelling complete?
An actual four-qubit CPU-simulated fidelity classifier has been trained and evaluated in one matched rotation. It ranked samples well, but detected zero of 16 attack-labelled assessment templates at its frozen cutoff. Further validation is required. [Simulator results](simulator-pilot.md).

### Is IBM Quantum required immediately?
No. The initial local simulator pilot is complete. Authorized IBM Quantum access will be useful for later physical-hardware validation. Faculty guidance can confirm access allocation and requirements.

### Can it block attacks or protect a real website now?
No. It operates in monitor-only mode, and independent validation is incomplete. Automated security decisions require additional evidence and safeguards.

### What is the next milestone?
Preregister additional grouped rotations, investigate calibration and input saturation without assessment leakage, and seek independent benign and attack evidence. Hardware and hybrid integration remain deferred.

### Where is the software source?
This public repository is a curated documentation-only showcase. Implementation and unpublished details are not distributed. The faculty can review the authorized local demonstration.

[Visual summary](visual-summary.md) · [Roadmap](roadmap.md) · [Home](../README.md)
