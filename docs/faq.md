# Faculty frequently asked questions

### What is QAIC-P-0070?
An academic research prototype investigating suspicious HTTP request detection with classical machine learning and a proposed quantum-enhanced approach. Current implementation is request-level research rather than general malware-file scanning.

### What have we completed?
Primary dataset preparation, multiple classical model experiments, a working local three-website demo, shared backend integration and two reliability diagnostics. The diagnostics are conditional passes, not production validation.

### Are the websites actually working?
Yes, the three interfaces were verified locally. The public repository contains historical screenshots, not hosted runnable applications. See the [demo guide](demo-guide.md).

### Is an actual trained AI model connected?
Yes. The local demonstration uses an existing classical research model and actual request-event observations. Its output is a research score, not a calibrated probability or a guaranteed attack decision.

### What do the research numbers mean?
The historical development candidate reported 96.55% precision and 39.44% recall. The external study evaluated 130,298 WAF-selected requests; its coverage is agreement with WAF selection, not confirmed attack recall. See the [research summary](research-summary.md).

### Why is quantum machine learning being investigated?
To test whether a compact quantum feature representation can add useful evidence compared with matched classical models. Quantum advantage is a research question, not a demonstrated result.

### Is quantum modelling complete?
No. The compact feature-preparation study is in progress. Quantum circuits, simulator-based training and matched experiments remain to be completed.

### Is IBM Quantum required immediately?
No. A local simulator is the proposed first step. Authorized IBM Quantum access will be useful for later physical-hardware validation. Faculty guidance can confirm access allocation and requirements.

### Can it block attacks or protect a real website now?
No. It operates in monitor-only mode, and independent validation is incomplete. Automated security decisions require additional evidence and safeguards.

### What is the next milestone?
Finish Phase 04A, verify the compact representation, then begin bounded quantum circuit research if scientifically justified.

### Where is the software source?
This public repository is a curated documentation-only showcase. Implementation and unpublished details are not distributed. The faculty can review the authorized local demonstration.

[Visual summary](visual-summary.md) · [Roadmap](roadmap.md) · [Home](../README.md)
