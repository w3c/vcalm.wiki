NOTE: When editing this page, DO NOT renumber the proposals. Always start the list entry with a number that is one greater than the existing highest numbered proposal.

This is a running list of proposals, sorted in dependency and then priority order.

1. PROPOSAL: Create potential data flow diagrams and place them in the Use Case document.
2. PROPOSAL: Use Juan's Use Cases and requirements document as a starting point.
3. <s>PROPOSAL: Create 3 VC HTTP API ReSpec specifications (e.g., Issuing, Verification, Presentation) in addition to the existing OAS file.</s>
4. <s>PROPOSAL: Create 1 ReSpec specification in addition to separating the existing OAS files into modular components.</s>
5. <s>PROPOSAL: Restructure the OAS specification into multiple json / yaml files, reusing JSON Schema and Tags.</s>
6. PROPOSAL: Identify a Lead Editor and 1-2 supporting Editors for each major section in the specification.
7. PROPOSAL: Identify a single Lead Editor for the work item, and define their responsibilities formally. 
8. PROPOSAL: The VC Issuer is a [GNAP Resource Server (RS)](https://www.ietf.org/archive/id/draft-ietf-gnap-resource-servers-00.html).
9. PROPOSAL: The VC Issuer SHOULD allow the VC Subject to use a [GNAP Authorization Server (AS)](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-05.html), as their agent.
10. PROPOSAL: The VC Issuer MUST allow the VC Subject or their agent to designate a GNAP RS as the VC Holder.
11. PROPOSAL: The VC Issuer MAY restrict the VC Subject's choice of Holder RS based on certification requirements including federation.
12. PROPOSAL: The interaction between Subject AS and VC Holder is out of scope for the VC Issuer HTTP API specification.
13. PROPOSAL: The VC Verifier is a [GNAP client](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-05.html).
14. PROPOSAL: The VC Verifier MAY restrict the VC Subject's choice of Holder RS based on certification requirements including federation. 
15. PROPOSAL: The interaction between Subject AS and VC Holder is out of scope for the VC Verifier HTTP API specification.
16. PROPOSAL: A VC Holder that does not support HTTP is out of scope for the VC Issuer HTTP API or VC Verifier HTTP API specifications.
17. PROPOSAL: A separate informational document can be created that describes the use of GNAP for non-HTTP transports and may be referenced in the VC Issuer and VC Verifier specifications.
18. <s>PROPOSAL: Create a VC HTTP API specification in ReSpec format so that we can document and iterate on the current client-server HTTP protocol for the purposes of issuing a Verifiable Credential.</s>

Old Proposals that reached consensus:

* [2021-04-22](https://w3c-ccg.github.io/meetings/2021-04-22-vchttpapi/):
  * RESOLVED: Create a use cases and requirements document.
  * RESOLVED: We will strive to assign one primary Editor and one secondary Editor (like peer programming) to the VC HTTP API Use Cases Document with well defined responsibilities associated with the position.
* [2021-04-29](https://w3c-ccg.github.io/meetings/2021-04-29-vchttpapi/):
  * RESOLVED: Use the use case template in Juan's Google Doc and Google Docs to collect use cases.
* [2021-05-06](https://w3c-ccg.github.io/meetings/2021-05-06-vchttpapi/):
  * RESOLVED: Create 1 ReSpec specification based on the OAS files, in addition to separating the existing OAS files into modular components.
* [2021-05-13](https://w3c-ccg.github.io/meetings/2021-05-13-vchttpapi/):
  * RESOLVED: Use Case initial timeline will be: 4 weeks gathering use cases & retro-documenting existing OAS files and use-cases (June 10 deadline) and then 4 weeks to distill with a goal of finishing that process by the July 8 meeting.