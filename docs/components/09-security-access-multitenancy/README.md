# 09 — Security, Access & Multi-tenancy

**Role in OA:** zero-trust across the platform — identity bound to the request, least privilege everywhere, tenants isolated, secrets managed.

![Security, Access & Multi-tenancy](assets/img-security.png)

## Responsibilities
- **Authentication & authorization** on every request and every service-to-service hop.
- **Identity that travels with the request** (OAuth2 token exchange / on-behalf-of), not inherited from network location.
- **mTLS** between services; **RBAC + ABAC** for data; **column/row-level security** and dynamic masking.
- **Secrets management**, key rotation, encryption at rest and in transit.
- **Tenant isolation**: per-tenant namespaces, quotas, and policy (logical or physical by assurance need).

## Key patterns
- **Zero-trust (NIST SP 800-207)**: never trust, always verify; authorize per request against policy.
- **Policy-as-code** (OPA-style) evaluated centrally, enforced at data and service layers.
- **Least privilege + short-lived credentials**; no shared service accounts across tenants/domains.
- **Defense-in-depth**: transport security (mTLS) + request auth (tokens) + data policy (RBAC/ABAC/masking) + audit.

## The confused-deputy problem (why this matters)
In multi-hop pipelines and agentic/ML services, RBAC designed for human principals breaks when a chain of services acts "on behalf of" someone and the acting identity becomes ambiguous. OA mitigates with token exchange (identity propagated per hop), signed request context, and per-hop authorization — so a long service chain can't quietly escalate scope.

## Key decisions
- Logical vs. physical tenant isolation (cost vs. assurance).
- Central policy engine and how it's enforced at each layer.
- Masking/classification model for PII/PCI and regulated data.

## Anti-patterns
- Perimeter trust ("inside the network = trusted").
- Shared service accounts and long-lived static credentials.
- Access rules re-implemented per engine (gaps, drift, shadow access).

## Illustrative open standards/tools
NIST SP 800-207 (zero-trust), OAuth 2.1 + token exchange (RFC 8693), mTLS/SPIFFE-SPIRE (workload identity), Open Policy Agent (policy), service mesh (Istio/Linkerd).
