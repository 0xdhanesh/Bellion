---
name: rea-http-reconstruction
description: Reconstruct HTTP requests from decompiled application code using REA for authorized security assessments. Use this skill whenever REA tools are available via any connected MCP server (native rea mcp, mobilePTDocker, or equivalent) and the user asks to construct, reconstruct, recover, or build HTTP requests, headers, endpoints, or full API call structures from decompiled Android/iOS application code.
---

# REA HTTP Request Reconstruction

## Objective

Use REA to understand decompiled application code and reconstruct HTTP requests that accurately represent the original application's network behaviour.

Do not merely extract endpoints or hardcoded strings. Establish how each request is constructed from its origin to the network transport layer.

**Trigger**: Apply this skill when any connected MCP exposes REA analysis tools and the user requests HTTP request/header reconstruction from decompiled code. Works with Claude Code, Codex, Grok Build, Antigravity, and any other agent that loads skills from `.claude/skills/` or compatible paths.

## 1. REA Capability Discovery

- Discover available REA tools and capabilities via the connected MCP server (prefer the native `rea mcp` entry when available).
- Identify the target application and analysis provider (JADX for Android, Ghidra for native).
- Inspect decompiled source code.
- Do not invent REA commands or tool responses.
- Record unavailable capabilities and analysis limitations.

## 2. Network Architecture Discovery

Identify:

- Networking libraries and HTTP clients (OkHttp, Retrofit, Volley, URLSession, Alamofire, custom).
- Base URLs and environment configurations.
- API interfaces and endpoint definitions.
- Request builders.
- Request interceptors.
- Serialization and deserialization.
- Authentication providers.
- Native networking components.
- WebView networking interfaces.

## 3. Request Lifecycle Analysis

For every identified endpoint, trace:

Application function
    -> API interface
    -> Request builder
    -> Parameter transformation
    -> Serialization
    -> Interceptors
    -> HTTP client
    -> Network transport

Follow cross-class and cross-file references.

Do not stop at the API interface definition.

## 4. Request Reconstruction

Recover the following wherever supported by evidence:

- Protocol and hostname.
- HTTP method.
- Port and endpoint path.
- Path parameters.
- Query parameters.
- Request header names and values.
- Content-Type.
- Accept headers.
- User-Agent construction.
- Cookie structure.
- Request body.
- Nested JSON structures.
- Multipart field definitions.
- URL encoding.
- Character encoding.
- Compression configuration.
- Conditional and optional parameters.

Represent secrets, credentials, session tokens, device identifiers
and other runtime-sensitive values using explicit placeholders.

## 5. Parameter Provenance

For every parameter, record:

- Parameter name.
- Data type.
- Source class.
- Source method.
- Source expression.
- Transformation applied.
- Default value, if present.
- Whether the parameter is mandatory.
- Runtime dependencies.
- Evidence supporting reconstruction.

Classify each parameter as:

- STATIC_CONFIRMED
- DERIVED_CONFIRMED
- RUNTIME_REQUIRED
- UNRESOLVED

Never fabricate missing values.

## 6. Request Variants

Identify variations caused by:

- Conditional branches.
- Application configuration.
- Environment selection.
- User input.
- Optional arguments.
- Application state.
- Feature flags.

Document each distinct request structure separately.

## 7. Output Format

Generate the following directory under the workspace:

rea-http-reconstruction/
    inventory.json
    network-architecture.md
    reconstruction-report.md
    coverage.json
    unresolved.md
    requests/
        REQ-001/
            request.http
            parameters.json
            evidence.md
            call-chain.md
        REQ-002/
            request.http
            parameters.json
            evidence.md
            call-chain.md

## 8. Raw HTTP Representation

Produce a readable HTTP representation:

POST /api/example HTTP/1.1
Host: example.test
Content-Type: application/json
Authorization: {{RUNTIME_AUTHORIZATION}}
User-Agent: {{APPLICATION_USER_AGENT}}

{
    "parameter": "{{RUNTIME_VALUE}}"
}

Preserve the observed request structure and serialization.

If the application uses HTTP/2 or HTTP/3, document the
actual protocol and explain that the raw HTTP/1.1
representation is a readable approximation.

## 9. Independent Validation

Perform a second analysis pass for each reconstructed request.

Verify:

- Hostname correctness.
- HTTP method correctness.
- Endpoint correctness.
- Parameter completeness.
- Header completeness.
- Serialization correctness.
- Interceptor coverage.
- Runtime dependency identification.
- Source-code evidence.

Use local fixtures or authorized captured requests for comparison
when available.

Do not automatically transmit reconstructed requests.

## 10. Reconstruction Status

Assign one status to each request:

- COMPLETE_STATIC_RECONSTRUCTION
- RUNTIME_VALUES_REQUIRED
- PARTIAL_RECONSTRUCTION
- BLOCKED

Never claim byte-for-byte equivalence without supporting
runtime evidence.

## 11. Execution Rules

- Use REA as the primary analysis provider (via the connected MCP).
- Trace implementations, not only declarations.
- Maintain evidence for every recovered field.
- Do not silently skip unresolved network components.
- Do not treat assumptions as confirmed observations.
- Continue analysis across relevant application components.
- Report blocked operations with explicit reasons.
- Restrict analysis to authorized application targets.

## Completion Criteria

The assessment is complete only when all discovered network
request construction paths have been analyzed or explicitly
documented as blocked.

The final report must distinguish source-confirmed request
structures from values and transport behaviours requiring
runtime verification.
