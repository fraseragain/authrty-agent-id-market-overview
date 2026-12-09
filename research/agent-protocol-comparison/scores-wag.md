# Scores: Workload Authorization Grant (WAG)

Scored independently, from the specification text only, against [rubric.md](rubric.md), [chain-rubric.md](chain-rubric.md) and [chain-rubric-general-actions.md](chain-rubric-general-actions.md). Review rules A to H from [chain-review.md](chain-review.md) and [general-review.md](general-review.md) applied. Sections A to C were written before any existing MCP score was read.

- **Spec:** Workload Authorization Grant, `draft-carleton-workload-authz-grant-02`, 2 November 2026. Individual Internet-Draft, Informational, "early, exploratory" (Note to Readers).
- **URL:** https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02
- **Basis:** `spec`. Read in full (sections 1 to 12).

How WAG was read:
- WAG is a profile of the RFC 7523 JWT bearer grant. The platform's Workload Identity Provider (WIP) signs a JWT naming one agent by opaque, never-reassigned `sub` (§4, §5.1). The agent presents it at an authorisation server's token endpoint and gets an access token under the AS's own policy (§5, §6.2).
- Agents act on their own behalf. "Access on behalf of a user or other principal is out of scope" (Abstract). The nearest thing to a principal in the rubric's sense (a person or organisation) is the customer organisation whose partition the WIP serves (§6.3).
- The operator in the rubric's sense is the Platform, identified by the WIP issuer identifier `iss`.
- Normative dependencies counted as core: RFC 7521, RFC 7523, RFC 7519, RFC 7515, RFC 8414, RFC 8707, RFC 8725 (all in §12.1). IDJAG and RFC 7523bis are informative only.
- The agent holds no key. The only signing key in the protocol is the WIP's. The grant is a bearer assertion, and client authentication is optional (§5, §9).

---

## A. Four-heading rubric (1 / 0.5 / 0)

| ID | Score | Justification |
|---|---|---|
| I1 | 0.5 | No person is conveyed: user-delegated access is out of scope (Abstract). The customer organisation is conveyed only as a WIP partition: a dedicated `iss`, or a tenant claim that is RECOMMENDED but not fixed (§6.3). |
| I2 | 1 | `iss` (REQUIRED) is the platform's WIP issuer identifier, an https URL, carried in every assertion and matched to a registration (§5.1, §6.1). |
| I3 | 0.5 | The WIP is an identity provider, "a third party in the sense of RFC 7521" (§5), and signs claims about the agent and optionally its tenant (§6.2, §6.3). It is the platform's own component, so for the operator this is self-assertion. Nothing attests the organisation itself. |
| I4 | 0 | Nothing ties `iss`, tenant or `sub` to a registered legal entity or a verified person. |
| A1 | 0.5 | The WIP signs every assertion and the AS MUST verify it under the registered key (§5.1, §6.1). The agent proves nothing: the assertion is bearer, client authentication MAY be absent (§5), and proof of possession is an open issue (§9). |
| A2 | 0.5 | Keys via a JWK Set URL or `jwks_uri` in RFC 8414 / OIDC metadata under the issuer, with an issuer-match MUST (§6.1). Publishing at a URL is only SHOULD, and a JWK Set "entered directly" is allowed (§6.1). |
| A3 | 0.5 | `exp`, `iat`, `jti` REQUIRED (§5.1), and assertions SHOULD be short-lived (§5). Rejecting a reused `jti` is optional, as in RFC 7523 §3, and listed as open (§9, §10). Requests to the resource server use a bearer access token. |
| A4 | 0 | No human authenticates. Workloads act on their own behalf (Abstract). |
| Z1 | 1 | The WAG is a JWT authorisation grant (RFC 7523 §2.1) exchanged for an OAuth access token (§5). OAuth is the core mechanism, so the scoped-token artefact counts (group 1 rule). |
| Z2 | 1 | `scope` claim (OPTIONAL, §5.1), `resource` naming the target, with audience restriction SHOULD (§5, RFC 8707), and `exp` time window. No amount or payee. |
| Z3 | 0.5 | Signed by the platform's WIP, not by the principal: "a token issued by a platform … on the principal's behalf" (rubric). |
| Z4 | 1 | `exp` REQUIRED (§5.1). AS MUST NOT issue refresh tokens and SHOULD NOT let access tokens outlive the assertion (§5). No revocation or sub-delegation. |
| C1 | 0 | No action record. §4 only says the AS MUST key any records for an agent on WIP and `sub`; it does not create a record. |
| C2 | 0 | Nothing to sign. |
| C3 | 0 | No dispute, refund or liability text. §7 says who must act on a failed token request, which is operational, not redress. |
| C4 | 0 | No log, registry or status list. |

Totals (original criteria):
- Identity 2 / 4
- Authentication 1.5 / 4
- Authorisation 3.5 / 4
- Accountability 0 / 4

### Amended criteria (used by the chart)

As defined in the README, Part 1, "Amended criteria: 'identifiable' and 'accountable key'", and the I1' and A2' readings in chain-review.md.

| Criterion | Score | Basis |
|---|---|---|
| I1' Principal identifiable | 0.5 | The organisation is reachable only through its WIP partition (`iss` or tenant claim, §6.3), which the AS administrator registered (§6). A named party (the platform) could resolve the partition, but nothing verifies the organisation or says anyone resolves it on request. No person at all (Abstract). |
| I2' Operator identifiable | 0.5 | `iss` is a bare https URL. Who may register a WIP, and how, is out of scope (§6, §10 fifth bullet). |
| A2' Key accountable and checkable | 0 | The agent has no key. The WIP key is self-published at its own `jwks_uri` or entered at registration (§6.1), so half (a) fails under rule E. Half (b) fails: rotation "without administrator action" (§6.1) and no revocation or historical validity. |

Amended totals (chart):
- Identity 1.5 / 4 (I1' 0.5, I2' 0.5, I3 0.5, I4 0)
- Authentication 1 / 4 (A1 0.5, A2' 0, A3 0.5, A4 0)
- Authorisation 3.5 / 4 (unchanged)
- Accountability 0 / 4 (unchanged)

---

## B. Chain rubric (purchases), 2 / 1 / 0

| Link | Score | Tests met / not met | Citation |
|---|---|---|---|
| L1 Principal identity | 1 | P1 partial: the customer organisation is identifiable only as a WIP partition (dedicated `iss` RECOMMENDED, else a tenant claim RECOMMENDED). A person is out of scope. P2 not met: nothing verifies the organisation. P3 not met. | Abstract; §6.3 |
| L2 Operator identity | 1 | O1 partial: the platform is named by `iss`, an https URL with no attestation of who controls it. O2 and O3 not met: the administrator's registration is the counterparty's own step and "outside the scope of this document". | §5.1 `iss`; §6; §10 |
| L3 Agent key binding | 0 | K1 not met: the agent holds no key (bearer grant, PoP open). The WIP key is self-published or entered at registration (rule E). K2 not met: rotation only, no revocation, no validity as at time of use. | §5; §6.1; §9 |
| L4 Delegation | 1 | D1 met: JWT authorisation grant exchanged for an access token. D2 met for scope (`scope` OPTIONAL), target (`resource`) and time (`exp`); no amount or payee. D3 partial: platform-signed. D4 met: `exp` REQUIRED, no refresh tokens (MUST NOT). D5: not defined; the grant is only "intended to compose with delegation mechanisms" (Abstract). | §5; §5.1; Abstract |
| L5 Session authentication | 1 | S1 not met: bearer assertion, client authentication MAY be absent, PoP an open issue. S2 partial: `exp`/`iat`/`jti` REQUIRED and expiry enforced (RFC 7523 §3), but `jti` single use is optional and open; bearer access token at the RS. S3 not met: no human. | §5; §5.1; §9; §10 |
| L6 Action conformance | 1 | A1 partial: the RS request carries the access token (Figure 1), audience-restricted to `resource` (SHOULD). WAG defines no RS-side text. A2 not met: authorisation is AS policy at token issuance only; scope at most. | §3 Figure 1; §5; §6.2 |
| L7 Evidence | 0 | E1, E2, E3 not met: no record of any action is defined. | none (§4 keys records but creates none) |
| L8 Redress | 0 | R1 and R2 not met. §7 names who must fix a failed token request (AS administrator or Platform); that is not liability or a dispute path. | §7 |
| L9 Trust anchor | 1 | T1 partial: the "Workload Identity Provider registration", an AS-local record of WIPs it trusts, is defined (verifier-local allowlist reading). T2 not met: no revocation or status; expiry alone does not count. | §2; §6; §6.1 |
| L10 Continuity | 1 | C1 partial: identity and grant are one WIP-signed JWT, so `iss`/`sub` are the same by construction; nothing says the access token carries them, and there is no record. C2 not met: the access token is not specified to reference the WAG, and no record exists. | §5; §5.1 |

Row: 1, 1, 0, 1, 1, 1, 0, 0, 1, 1. **Chain score (minimum): 0.** **Total: 7 / 20.**

---

## C. General-actions rubric, 2 / 1 / 0

L1, L2, L3, L9 and L10 are carried from section B. None rests on a payment mechanism, so rule H changes nothing.

| Link | Score | Tests met / not met (rewritten where the variant rewrites them) | Citation |
|---|---|---|---|
| L1 Principal identity | 1 | Carried. | §6.3 |
| L2 Operator identity | 1 | Carried. | §5.1, §6 |
| L3 Agent key binding | 0 | Carried. | §6.1, §9 |
| L4 Delegation | 1 | D1 met. D2 (rewritten) partial: `resource` names the resource server and `exp` the time window, but the operation and data scope only through a generic, OPTIONAL `scope`; no recipient, count or rate. D3 partial (platform-signed). D4 met. | §5; §5.1 |
| L5 Session authentication | 1 | S1 not met. S2 partial (as section B). S3 (rewritten) not met: no step-up of any kind; no human in the flow. | §5; §9 |
| L6 Action conformance | 1 | A1 (rewritten) partial: the access token goes with every RS request, for any action, but only in Figure 1 (non-normative). A2 (rewritten) not met: no check of "this operation on this resource" is defined; at most scope plus audience. | §3 Figure 1; §5; §6.2 |
| L7 Evidence | 0 | E1 (rewritten), E2, E3 and E4 not met: no record of what was done, and no signed outcome. | none |
| L8 Redress | 0 | R1 (rewritten) not met: §7 names who must act on a failed token request, not who answers for an action. R2 (rewritten) not met: no cancel, rollback or grant revocation (rule F would give partial for revocation; WAG defines none, only expiry). | §5; §7 |
| L9 Trust anchor | 1 | Carried. | §6 |
| L10 Continuity | 1 | Carried. | §5.1 |

Row: 1, 1, 0, 1, 1, 1, 0, 0, 1, 1. **Chain score (minimum): 0.** **Total: 7 / 20.**

Action classes (rule G):

| Class | Rating | Basis |
|---|---|---|
| A. Read | partial | Only through a free-form `scope` (example "tickets:read", §5.1) and AS policy (§6.2). No defined semantics. |
| B. Communicate | partial | Same generic hook (example "comments:write", §6.2.1). |
| C. Change state | partial | Same generic hook. |
| D. Legally significant act | partial | Same generic hook, by the rule G corollary. In practice an agent acting for itself has no principal to bind. |
| E. Pay | partial | Same generic hook. WAG has no payment semantics. |
| F. Delegate onward | no | Onward delegation is out of scope; the grant only "is intended to compose with" delegation mechanisms (Abstract). No refresh tokens, audience SHOULD be restricted to one resource (§5). Token exchange is mentioned only for how an agent *obtains* a WAG (§5). |

---

## D. MCP delta: would the experimental WIF extension change any MCP score?

Read after sections A to C were written: `scores-group-1.md` §2, `chain-scores-group-1.md` §2, `general-scores-group-a.md` §2, the MCP rows in `chain-review.md` and `general-review.md`, and `scores.json`. Extension read: `ext-auth` `specification/experimental/` "Workload Identity Federation" (WIF).

What WIF adds on top of WAG: it makes `resource` MUST (WAG: RECOMMENDED), makes audience restriction of the access token MUST (WAG: SHOULD), and makes the `authorization_grant_profiles_supported` metadata value MUST (WAG: SHOULD). Everything else is "as defined in WAG". It is for clients "acting as itself rather than on behalf of a user", so it adds a second mode with no human principal; it does not strengthen the user mode that EAA covers.

**Is it an "official extension" under rule A?** My reading: it is published in the protocol's own spec set (the `modelcontextprotocol/ext-auth` repository), so rule A's ceiling applies: it can count, but only as partial. The case against: it sits in `experimental/`, not `stable/` like EAA, which the reviewer credited because it carries a protocol revision ("Protocol Revision 2026-07-28", chain-review.md, MCP L1 row). An experimental extension is close to the "roadmap or future work" that the rubric scores 0. **Flagged.** It makes no difference here, because no cell moves on either reading. A second point: WIF incorporates WAG by reference ("Anything not stated here is as defined in WAG"). That is a normative base, not a MAY or SHOULD pointer, so I read WAG's text as part of the extension. Rule A would otherwise give the WAG content nothing.

### Four-heading rubric (MCP current → with WIF)

| Cell | Current | With WIF | Reason |
|---|---|---|---|
| I1 | 0.5 | 0.5 | WIF adds at most a tenant partition (example `tenant` claim). Already 0.5 through EAA's ID-JAG `sub`; an extension cannot exceed 0.5. |
| I2 | 0.5 | 0.5 | WIF adds the WIP `iss` (REQUIRED inside the extension). Rule A caps it at 0.5, the score CIMD already has. |
| I3 | 0.5 | 0.5 | The WIP is an identity provider for the workload, but it is the platform's own component. No more than EAA's IdP gives. |
| I4 | 0 | 0 | No legal identity. |
| A1 | 0.5 | 0.5 | WAG is bearer, PoP is an open issue (WAG §9). The WIP signature adds nothing EAA's ID-JAG signature lacks. |
| A2 | 0.5 | 0.5 | WIP `jwks_uri`, publishing at a URL is SHOULD. Extension, so at most 0.5. |
| A3 | 0.5 | 0.5 | `jti`/`exp` on the assertion, as EAA already gives. |
| A4 | 1 | 1 | WIF has no human; core's OAuth sign-in is unaffected. |
| Z1, Z2, Z4 | 1, 1, 1 | 1, 1, 1 | Already full. WIF's `resource` MUST and audience MUST change nothing at Z2. |
| Z3 | 0.5 | 0.5 | Platform-signed, as EAA's IdP-signed ID-JAG. |
| C1 to C4 | 0 | 0 | WAG defines no record, redress or audit. |
| I1', I2', A2' | 0.5, 0.5, 0 | 0.5, 0.5, 0 | I2': `iss` is a bare URL. A2': WIP key self-published (rule E), no historical validity. |

Totals unchanged: Identity 1.5, Authentication 2.5, Authorisation 3.5, Accountability 0 (amended: Identity 1.5, Authentication 2).

### Chain rubric, purchases (MCP current → with WIF)

| Link | Current | With WIF | Reason |
|---|---|---|---|
| L1 | 1 | 1 | Organisation partition only; EAA already gives the partial. |
| L2 | 1 | 1 | WIP `iss` is O1 partial (bare URL), the same as CIMD. |
| L3 | 0 | 0 | No agent key; WIP key self-published (rule E); no K2. |
| L4 | 1 | 1 | D3 stays partial (platform-signed). |
| L5 | 1 | 1 | S1 not met (bearer); S2 partial already via EAA `jti`. |
| L6 | 1 | 1 | `resource` and audience restriction become MUST, but the check is still audience and scope, which is partial under the A2 reading. |
| L7 | 0 | 0 | No record. |
| L8 | 0 | 0 | None. |
| L9 | 1 | 1 | WIP registration is another verifier-local allowlist (T1 partial, already met). No T2. |
| L10 | 0 | 0 | The reviewer scored MCP 0 because the ID-JAG's `sub` is not carried into the access token and there is no record (chain-review.md, MCP L10). WIF has exactly the same shape. See flag 1: my WAG L10 = 1 reads this differently. On my reading WIF would give partial, but so would EAA's ID-JAG already, so the consistent answer is "no change" either way. |

Chain 0, total 6 / 20: unchanged.

### General-actions rubric (MCP current → with WIF)

| Link or class | Current | With WIF | Reason |
|---|---|---|---|
| L4 to L7 | 1, 1, 1, 0 | 1, 1, 1, 0 | As above. `resource` names the MCP server, not an operation. |
| L8 | 1 | 1 | Rests on core cancellation; WIF adds nothing. |
| L1 to L3, L9, L10 | 1, 1, 0, 1, 0 | unchanged | As in the purchase table. |
| Classes A to E | partial | partial | Generic scope only. |
| Class F | no | no | WIF gives no onward grant, and token passthrough is still forbidden. |

Chain 0, total 7 / 20: unchanged.

**Net effect: no MCP cell changes.** WIF adds a workload-only mode whose strongest elements (a platform-named `iss`, a signed short-lived assertion, an issuer allowlist at the AS) match what CIMD and EAA already earn. Rule A caps it at partial. It adds nothing at the links where MCP scores 0 (L3, L7, L8, L10, Accountability).

---

## E. Flags

1. **WAG L10 = 1 (sections B and C).** I gave C1 partial because the identity and the grant are one WIP-signed JWT. After writing, I found the reviewer scored MCP L10 = 0 for the same shape (ID-JAG as identity and grant, access token need not carry `sub`, no record). Applying that reading gives WAG L10 = 0, totals 6 / 20 in both chain tables. I left my independent score and recommend aligning it to 0 for consistency.
2. **I1 = 0.5, I1' = 0.5, L1 = 1.** These rest on reading the customer organisation behind the WIP partition (§6.3) as the principal. WAG says user access is out of scope and agents act "on their own behalf"; on a strict reading there is no principal, giving I1 = 0, I1' = 0, L1 = 0.
3. **I3 = 0.5.** WAG calls the WIP "a third party in the sense of RFC 7521" (§5), but it is the platform's own component. 0 is defensible (operator vouching for itself and its own customers).
4. **A1 = 0.5.** The WIP signs each assertion (an operator key-possession proof, as A2A got credit for card signing), but presentation is bearer. 0 is defensible if A1 is read as the presenting agent's proof.
5. **A3 = 0.5, L5 S2 partial.** `exp` is enforced (RFC 7523 §3) and `jti` is REQUIRED, but single use is optional and open (§9). 1 is arguable on the "timestamp window" wording.
6. **Z2 = 1.** `scope` is OPTIONAL and `resource` RECOMMENDED; only `exp` is required. Scored 1 under the group 1 rule that OAuth scopes count; 0.5 is arguable.
7. **L6 = 1.** WAG has no resource-server text; A1 partial rests on Figure 1 (non-normative) and RFC 6749 bearer use. 0 is defensible.
8. **Class F = no.** The rule G corollary ("a generic hook reaches every class it can name") could make it partial via a free-form `scope`. I kept "no" as MCP's F is "no" and nothing in WAG supports onward action.
9. **Rule A status of WIF (section D).** Experimental folder; my reading is "partial at most". It moves no cell either way.

---

## Review (9 Dec 2026)

Reviewer: independent of the scorer, applying the same rules as [chain-review.md](chain-review.md) and [general-review.md](general-review.md). The scorer's tables above are left as written. Two cells change:

| Cell | From → to | Reason | Citation |
|---|---|---|---|
| I3 (four headings) | 0.5 → 0 | The draft calls the WIP "a third party in the sense of [RFC7521]", which means a party other than the client, not one independent of the operator. The WIP is "operated by the platform" (Abstract), so the operator's identity is self-asserted, and nothing attests the customer organisation. | Abstract; §5 |
| L10 (both rubrics) | 1 → 0 | Rule B, and the same reading as MCP L10 = 0 for the ID-JAG. C1 needs the same principal in the identity, the grant *and* the action record. WAG defines no record, the access token is not required to carry `sub`, and `sub` names the agent, not a principal. C2 is not met. Scorer's flag 1. | §5; §5.1; chain-review.md (MCP L10) |

Scorer's flags 2 to 9 were checked and the scores kept. Each matches how the same shape was scored for MCP (I1 and I3 via EAA, A1 and A3 bearer with `jti`, Z2 scope plus audience, L6 partial on scope only, class hooks through a free-form scope).

**MCP delta.** Accepted. The experimental Workload Identity Federation extension changes no MCP cell, whether or not an `experimental/` extension counts under rule A.

### Final scores

| Rubric | Scores |
|---|---|
| Four headings, original | Identity 1.5 (I1 0.5, I2 1, I3 0, I4 0) · Authentication 1.5 · Authorisation 3.5 · Accountability 0 |
| Four headings, amended (chart) | Identity 1 (I1' 0.5, I2' 0.5) · Authentication 1 (A2' 0) · Authorisation 3.5 · Accountability 0 |
| Chain, payments | L1–L10: 1, 1, 0, 1, 1, 1, 0, 0, 1, 0. Chain 0, total 6 / 20 |
| Chain, general actions | L1–L10: 1, 1, 0, 1, 1, 1, 0, 0, 1, 0. Chain 0, total 6 / 20 |
| Action classes | Read, communicate, change an account, legally significant act, pay: hook. Instruct another agent: none |
