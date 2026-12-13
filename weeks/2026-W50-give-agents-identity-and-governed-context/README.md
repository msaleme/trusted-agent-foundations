# Agents need their own identity and a governed shared context, across every vendor

**Week 2026-W50 (Dec 7-13, 2026) · Tags: agent-identity, MCP, governance, master-data, context**

**Thesis:** An agent that borrows an employee's login and builds its own context is a security and consistency risk. The fix has three layers: a distinct identity per agent, tool-level authorization at the gateway, and context assembled from governed data. Salesforce, MuleSoft and Informatica each document a piece of each layer, but the pieces are not yet one product, and identity itself is a contested market.

> Status labels used below: **GA** = the vendor states general availability. **Documented** = shipping docs exist but the page does not state a maturity level. **Not verified** = I did not find a public source this run. Nothing here is based on non-public information. See [SOURCES.md](SOURCES.md).

## 1. Why now

- **Salesforce announced Agent Identity and Agent Memory on Dec 3.** The announcement says many agents today operate under the same login as the employee they work for, which makes human and agent actions hard to tell apart. It states that Agent Memory, Context Assembly and Salesforce Catalog are generally available now, and that Agent Identity with Scoped Access is generally available Dec 8 [S1].
- **The same announcement frames it as a multi-vendor problem.** It says agents are built on different technologies, each with its own integrations, permissions and knowledge sources, and that it works with third-party assistants including Claude, ChatGPT and Copilot [S1]. The numbers in that framing (agent counts, silo rate) are Salesforce's own claims; I have not found independent confirmation.
- **The protocol layer has been moving toward enterprise authorization.** MCP's maintainers marked the Enterprise-Managed Authorization extension stable on Jun 18, and the 2026-07-28 spec release lists authorization hardening [S3].
- **Identity vendors are building the same thing.** Microsoft's Entra Agent ID documentation (last updated Nov 17) describes agent identities with OAuth 2.0, MCP and A2A support, including third-party agents [S4]. Okta's product page describes governing agents from one control plane while employees keep their logins [S5].
- **Caveat on "this week."** Only the Salesforce announcement is dated inside this week's window. The Microsoft, Okta, MuleSoft and Informatica pages are current documentation, not new announcements. I could not find independent news coverage dated Dec 7-13 with the tools available this run.

## 2. The foundational need

Three things break when agents run without their own identity and a shared, governed context:

1. **Attribution.** If an agent acts under an employee's login, the audit log says the employee did it. You cannot tell who or what acted, and you cannot revoke the agent without locking out the person.
2. **Over-permission.** An agent inherits everything its user can do, not what the task needs. Scoped access limits the blast radius of a bad prompt or a compromised tool.
3. **Inconsistency.** If every agent team builds its own retrieval and memory, two agents give the customer two different answers.

**Failure scenario.** A renewal agent and a support agent both run under a sales rep's login. The support agent updates a customer's address from an email thread. The renewal agent, working from its own copy of the data, quotes the old address. The audit trail shows only the rep. Nobody can say which agent changed what.

## 3. Need-to-capability map

| Need | MuleSoft | Informatica | Salesforce | Status | Source |
|---|---|---|---|---|---|
| Distinct agent identity, scoped to the acting user's permissions | Authentication policies at the gateway (must be applied before the MCP access policy) | Role-based access to master data through its MCP server | Agent Identity and Scoped Access | Salesforce: **GA per announcement (Dec 8)**. MuleSoft: **Documented**. Informatica: **Not verified** (page states role-based access, no maturity) | S1, S7, S9 |
| Inventory and discovery of agents, MCP servers and APIs | Agent Fabric registry ("Portfolio") and scanners that auto-register assets from connected platforms | Governance catalog (CDGC) appears as a source in the Agent Fabric catalog | Not covered in the sources read | MuleSoft: **Documented** | S6 |
| Tool-level authorization at runtime | MCP Attribute-Based Access Control policy (Cedar rules over claims, headers, IP, tier) and MCP Global Access policy (allow/block by tool, resource, prompt) | Not covered | Scoped Access limits what an agent can do in Salesforce | MuleSoft: **Documented**, since Omni Gateway v1.9.3 | S7, S8, S1 |
| Governed shared context | Expose existing APIs as MCP servers; broker for multi-agent work | MDM MCP Server: entity create/search/cleanse/update on master data, with governance and lineage | Agent Memory and Context Assembly, built on Data 360 | Salesforce: **GA**. Informatica: **Documented** (blog, no maturity stated) | S1, S6, S9 |
| Audit of agent actions | Not verified | Governance and lineage tracking cited for master data | States actions are authorized and auditable (quoted from an executive, not a feature spec) | **Not verified** as a complete trail | S1, S9 |

An empty or "not verified" cell is a real gap in the public documentation I read, not filler.

## 4. Reference architecture

This is a **proposed pattern** assembled from the documented pieces above. It is not a vendor-published reference design, and I have not verified that these components are wired together this way out of the box. Diagram source: [architecture.mmd](architecture.mmd).

```mermaid
flowchart LR
  subgraph Agents
    A1[Agentforce agent]
    A2[Third-party assistant]
    A3[Custom agent]
  end
  IdP[Agent identity<br/>Salesforce Agent Identity / Entra / Okta]
  GW[Omni Gateway<br/>authn + MCP ABAC + Global Access]
  subgraph Tools
    T1[Salesforce via Headless Toolkit]
    T2[Informatica MDM MCP Server]
    T3[APIs exposed as MCP servers]
  end
  CTX[Context<br/>Agent Memory + Context Assembly]
  REG[Agent Fabric registry + scanners]
  A1 & A2 & A3 -->|1. authenticate| IdP
  A1 & A2 & A3 -->|2. tool call + identity token| GW
  GW -->|3. allow / deny per tool| T1 & T2 & T3
  T1 & T2 --> CTX
  REG -. discovers .-> A1 & A2 & A3 & T3
```

**One request, end to end.**
1. A renewal agent authenticates and receives its own identity, scoped to the permissions of the employee it acts for.
2. It calls an MCP tool through the gateway, presenting that identity.
3. The gateway's authentication policy validates the token, then the Cedar rule decides whether this agent may call this tool.
4. The tool, here master data from the MDM MCP server, returns the governed record.
5. Context Assembly supplies only the relevant memory and data for the task, based on the agent's identity and permissions.
6. The registry already lists the agent and the tool, so an administrator can see what exists.

## 5. Implementation blueprint

1. **Inventory first.** Point Agent Fabric scanners at the platforms where agents run and review what is registered in the registry. You cannot govern what you have not found [S6].
2. **Pick the identity authority per agent family.** Salesforce Agent Identity for agents acting inside Salesforce; Entra or Okta where your workforce identity already lives [S1, S4, S5]. Avoid two authorities for the same agent.
3. **Put MCP traffic behind Omni Gateway.** Apply an authentication policy, then the MCP Attribute-Based Access Control policy, which the docs require in that order [S7].
4. **Start with deny-by-default tool lists.** Use the Global Access policy to expose only the tools you intend; block rules always win over allow rules [S8].
5. **Front master data with the MDM MCP server** so agents read governed records, not copies [S9].
6. **Let Agent Memory assemble context** for Salesforce-resident agents, and decide explicitly what each agent may read and write back [S1].
7. **Test attribution.** Run one agent action and confirm your audit trail shows the agent, not the employee.

## 6. Risks, gaps and alternatives

- **MCP spec lag in MuleSoft's policy docs.** Both MuleSoft MCP policy pages state support for MCP version 2025-06-18 and earlier [S7, S8]. The current spec is 2026-07-28 [S3]. Confirm compatibility with your clients before relying on these policies.
- **Local Mode.** Neither MuleSoft MCP policy is supported in Local Mode [S7, S8].
- **No single identity story.** Salesforce, Microsoft and Okta all offer agent identity. For a mixed estate, the integrated answer is "pick one authority and federate", not "buy all three". Entra Agent ID, for example, covers non-Microsoft agents through a sidecar SDK or workload identity federation [S4], and Okta describes support for Cross App Access with multiple identity providers [S5].
- **Licensing is a gate.** Entra's page ties some agent security features to Microsoft 365 E7 or an Agent 365 add-on [S4]. Salesforce's announcement notes pricing and availability vary and are subject to change [S1].
- **Informatica's MCP evidence is a blog.** The MDM MCP Server post is undated and states no maturity level [S9]. Treat it as direction, not a commitment.
- **Audit is the weakest cell.** I found no public source describing an end-to-end audit trail across the three platforms.
- **Open standards to watch:** MCP authorization extensions, and A2A for agent-to-agent calls [S3, S4].

## 7. Monday checklist

1. Can you list every agent running in your company, including ones teams built themselves?
2. Does each agent have an identity separate from its human user's?
3. Can you revoke one agent without affecting the person?
4. Is every MCP server reachable only through a gateway you control?
5. Does each agent see only the tools it needs, with a deny-by-default list?
6. Does the audit log distinguish agent actions from employee actions?
7. Do agents read customer facts from one governed source instead of private copies?
8. Do you know which identity authority is the source of truth for each agent family?

## 8. What I'd watch next week

- Whether Salesforce's Dec 8 GA of Agent Identity shows up in release notes and the Headless Toolkit docs.
- Whether MuleSoft's MCP policy docs move to the 2026-07-28 spec.
- Independent reporting or analyst commentary on agent identity, to replace the single-vendor dating in this brief.

**Related work by the author:** [houston-mcp-omni-gateway-demo](https://github.com/msaleme/houston-mcp-omni-gateway-demo) (MCP through MuleSoft Omni Gateway with Agentforce and Claude Desktop). Not reviewed as part of this brief's research.

## Disclaimer

> Personal work by Mike Saleme. Views are my own and are not official statements of Salesforce, MuleSoft or Informatica.
> Based only on public sources, cited in SOURCES.md. Product capabilities change; verify against current official
> documentation before relying on anything here. Not legal or compliance advice.
