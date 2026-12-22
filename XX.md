NIP-XX
======

Semantic Connections and Hyperedges
-----------------------------------

`draft` `optional`

This NIP defines `kind:9803`, a "connection" event, to assert a meaningful relationship (a directed edge, undirected edge, or N-way hyperedge) between two or more Nostr events and/or external media anchors (webpages, domains, books, tracks, videos, podcasts, papers, etc.). It also defines an optional addressable event, `kind:39803`, allowing communities to publish extensible, decentralized relation vocabularies directly on Nostr.

Combined with [NIP-84](84.md) highlights (text spans and media timestamp ranges), [NIP-73](73.md) external content IDs, [NIP-25](25.md) reactions, [NIP-22](22.md) comments, and Web of Trust filtering, `kind:9803` enables decentralized, Sybil-resistant associative browsing for both humans and autonomous agents without requiring custom relay indexes.

## Rationale

Existing Nostr events support implicit structural links: replies reference parents ([NIP-10](10.md), [NIP-22](22.md)), highlights reference sources ([NIP-84](84.md)), and lists group items ([NIP-51](51.md)). However, there is no standard way to assert a **first-class, typed, explainable relationship** connecting arbitrary items across Nostr and the wider web—such as:

- *"This 20-second YouTube clip contradicts that paragraph in an article."*
- *"This Tidal/Spotify track samples this older recording."*
- *"These three papers and one podcast excerpt together form a reading trail on topic X."*

Making the connection itself a regular Nostr event (`kind:9803`) allows users to vote on connections ([NIP-25](25.md)), discuss them ([NIP-22](22.md)), zap curators ([NIP-57](57.md)), delete their own connections ([NIP-09](09.md)), and even connect connections.

## Format

A connection event MUST use `kind:9803`.

- `.content`: Plaintext human-readable explanation describing *why* the endpoints are connected. MAY be empty, though a concise explanation is RECOMMENDED for both human readers and AI agents. [NIP-27](27.md) `nostr:` references MAY be used inside `.content`.
- `.tags`: MUST include at least **two endpoint tags** (`e`, `a`, `r`, `i`, or `p` with an endpoint role) so that standard Nostr relays can index and query connections by any participating node.

### Endpoint Tags and Positional Conventions

All endpoint tags use standard single-letter names so relays index them natively (`#e`, `#a`, `#r`, `#i`, `#p`):

| Tag | Format | Notes |
|---|---|---|
| `e` | `["e", "<event-id>", "<relay-url>", "<role>", "<pubkey>"]` | Regular Nostr event (e.g., `kind:9802` highlight/media clip, `kind:1`, `kind:1111`, `kind:9803`). `<relay-url>` MAY be `""`. `<pubkey>` is OPTIONAL but RECOMMENDED for outbox-model discovery ([NIP-10](10.md)). |
| `a` | `["a", "<kind>:<pubkey>:<d-tag>", "<relay-url>", "<role>"]` | Addressable Nostr event (e.g., `kind:30023` article, `kind:30818` wiki). `<relay-url>` MAY be `""`. |
| `r` | `["r", "<normalized-url>", "<role>"]` | Canonical HTTP(S) URL (without tracking parameters or unnecessary fragments), following [NIP-84](84.md). |
| `i` | `["i", "<external-id>", "<url-hint>", "<role>"]` | External Content ID per [NIP-73](73.md) (e.g., `doi:...`, `isbn:...`, `podcast:item:guid:...`, `youtube:video:...`, `spotify:track:...`, `isrc:...`, `web:domain:<hostname>`). `<url-hint>` MAY be `""` so `<role>` always occupies index 3. Because relay `#i` queries are case-sensitive, publishers SHOULD use canonical [NIP-73](73.md) normalization (e.g., lowercase DOIs such as `doi:10.48550/arxiv.2601.00001`, hyphenless ISBN-13s, lowercase hostnames). |
| `p` | `["p", "<pubkey-hex>", "<relay-url>", "<role>"]` | A Nostr identity acting as a graph node (`from`, `to`, or `member`). Pubkeys merely mentioned in `.content` MUST use role `"mention"` (per [NIP-84](84.md)) so clients do not treat them as graph endpoints. |

### Endpoint Roles (`<role>`)

Every endpoint tag SHOULD specify a `<role>`:

- `"from"` — Origin / subject endpoint of a directed connection (e.g., in `A contradicts B`, `A` is `"from"`).
- `"to"` — Destination / object endpoint of a directed connection (e.g., in `A contradicts B`, `B` is `"to"`).
- `"member"` — Participant in an undirected connection or N-way hyperedge / trail. When presenting an ordered trail, clients SHOULD preserve the order of `"member"` tags as they appear in `.tags`.

An event MAY combine multiple `"from"` and/or multiple `"to"` tags to form a **directed hyperedge** (for example, two primary sources supporting one claim). If `<role>` is omitted on an endpoint tag (`e`, `a`, `r`, `i`), clients SHOULD interpret it as `"member"`.

### Optional Context Hints (`"context"`)

When an endpoint is a fine-grained Nostr anchor (such as a `kind:9802` text highlight or audio/video clip) pointing to an external webpage or media asset—or when an endpoint has alternate canonical mirrors (such as an arXiv preprint DOI/URL alongside a published journal DOI)—publishers MAY include additional `r` or `i` tags with role `"context"` referencing the container or mirror URL / NIP-73 identifier:

```json
["r", "https://example.com/article-a", "context"]
["i", "youtube:video:dQw4w9WgXcQ", "", "context"]
["i", "doi:10.48550/arxiv.2607.24243", "https://arxiv.org/abs/2607.24243", "context"]
```

Tags marked `"context"` are **not** endpoints; they exist solely as relay-indexed discovery hints so clients visiting a container URL, media item, or mirror identifier can discover connections in a single relay query without misinterpreting the extra tags as separate endpoints of a hyperedge.

### Relation Type ([NIP-32](32.md) Labels)

Connection events SHOULD specify a relation predicate using [NIP-32](32.md) `L` and `l` tags:

```json
["L", "relation"],
["l", "builds-on", "relation"]
```

Using `L` / `l` allows relays to filter connections by predicate (`#l: ["builds-on"]` or `#l: ["contradicts"]`) and allows specialized communities to publish unauthoritative domain vocabularies (`kind:39803`) or reverse-DNS namespaces (e.g. `["L", "org.discoursegraph.relation"]`) without modifying this NIP.

#### Minimal Generic Core Vocabulary (`"relation"` namespace)

To stay small, universal, and domain-neutral, the built-in `"relation"` namespace defines only eight generic predicates. Clients SHOULD support these fallback predicates and render their natural inverse when viewing the `"to"` endpoint:

| Category | `l` Predicate | Directed? | Label on `"from"` node | Inverse label on `"to"` node |
|---|---|---|---|---|
| **Attribution** | `created-by` | Yes | Created by | Created |
| **Equivalence** | `same-as` | No (`member`) | Same as | Same as |
| **Derivative** | `builds-on` | Yes | Builds on | Built upon by |
| **Derivative** | `inspired-by` | Yes | Inspired by | Inspired |
| **Associative** | `similar-to` | No (`member`) | Similar to | Similar to |
| **Associative** | `reminds-of` | Yes | Reminds of | Reminded by |
| **Associative** | `related` | No (`member`) | Related to | Related to |
| **Curation** | `trail` | No (`member`) | Part of trail | Part of trail |

`created-by` attributes a work (`"from"` — preferring stable [NIP-73](73.md) identifiers such as `doi:`, `isbn:`, `youtube:video:`, or `isrc:` when available, with the page URL optionally attached as a `"context"` hint) to its Nostr creator pubkey(s) (`"to"` `p` tag(s); multiple `"to"` tags MAY be used for co-authors). Clients SHOULD distinguish **self-claimed** attributions (`event.pubkey` matches a `"to"` creator pubkey) from **third-party attributions**, and MAY surface [NIP-25](25.md) `+`/`-` reactions from the viewer's Web of Trust (excluding the signer) as peer corroboration or dispute signals. Fine-grained credit roles (such as `edited-by`, `translated-by`, `supervised-by`, or `performed-by`) belong in custom `kind:39803` vocabulary packs.

`same-as` asserts that two or more endpoints represent the same underlying work, file, or entity across platforms or storage layers (for example, linking a streaming track to a direct download URL, BitTorrent infohash, archive snapshot, or mirror). If no `l` tag is present, clients SHOULD default to `"related"`.

Domain-specific predicates — such as epistemic/discourse relations (`supports`, `contradicts`, `cites`, `replicates`, `refutes`), musicology (`samples`, `covers`, `live-rendition-of`), film motifs, or legal citations — intentionally live outside the core namespace as unauthoritative, community-maintained `kind:39803` vocabulary packs.

#### Extensible Relation Vocabularies (`kind:39803`)

Communities, research groups, or specialized applications MAY extend beyond the core `"relation"` namespace in two ways:

1. **Ad-hoc reverse-DNS namespaces ([NIP-32](32.md))**: Use a reverse-DNS `L` namespace such as `["L", "org.discoursegraph.relation"]` and `["l", "refutes", "org.discoursegraph.relation"]`. Clients that do not recognize a predicate SHOULD fall back to rendering the raw predicate slug cleanly (e.g., replacing hyphens with spaces).
2. **Nostr-native Vocabulary Packs (`kind:39803`)**: An addressable event (`kind:39803`) MAY publish a machine-readable relation vocabulary directly on Nostr so any client can dynamically render human-friendly labels, inverse labels, directionality, and picker descriptions without hardcoding them.

A `kind:39803` vocabulary event uses:
- `["d", "<slug>"]` — Identifier of the vocabulary pack (e.g., `"music"`, `"academic-review"`, `"film-motifs"`).
- `["title", "<name>"]` — Human-readable display name for the vocabulary.
- `["description", "<text>"]` — Optional summary of when to use this vocabulary.
- Repeated `["rel", "<predicate>", "<direction>", "<from-label>", "<to-label>", "<short-description>"]` tags, where:
  - `<predicate>` is a lowercase kebab-case slug (e.g., `"interpolates"`, `"replicates"`).
  - `<direction>` is `"directed"` (uses `"from"`/`"to"`) or `"undirected"` (uses `"member"`).
  - `<from-label>` is the display label when viewing the `"from"` (or `"member"`) node.
  - `<to-label>` is the inverse display label when viewing the `"to"` node (same as `<from-label>` if `"undirected"`).
  - `<short-description>` is OPTIONAL tooltip/picker guidance for annotators and AI agents.
- `.content`: Optional extended documentation or usage notes.

To reference a predicate from a `kind:39803` vocabulary in a `kind:9803` connection event, use its canonical address `39803:<pubkey>:<d-tag>` as the [NIP-32](32.md) namespace:

```json
["L", "39803:<vocab-author-pubkey>:<d-tag>"],
["l", "replicates", "39803:<vocab-author-pubkey>:<d-tag>"]
```

Because `kind:39803` is addressable and signed by a pubkey, clients can apply the same Web of Trust filtering (or allow users to subscribe to curated vocabulary packs from authors they trust) while keeping the core `"relation"` vocabulary small, universal, and interoperable.

### Optional Metadata Tags

- `["title", "<string>"]`: Short title for the connection or multi-node trail.
- `["t", "<lowercase-topic>"]`: Topic hashtags for discovery.
- `["k", "<kind-or-nip73-kind>"]`: Optional endpoint kind hints for clients that want to filter by target modality.

## Interaction with Existing NIPs

- **Voting / Quality Signals ([NIP-25](25.md))**: Users upvote or downvote a connection by publishing `kind:7` reactions (`"+"` / `"-"`) referencing the `kind:9803` event via `e` and `p` tags. Clients SHOULD filter and weight votes using the viewer's Web of Trust to prevent Sybil manipulation.
- **Discussion ([NIP-22](22.md))**: Users discuss a connection by publishing `kind:1111` comments with `["E", "<connection-id>", ...]` and `["K", "9803"]`.
- **Deletion ([NIP-09](09.md))**: Authors remove or supersede a connection by publishing a `kind:5` deletion request targeting the `kind:9803` event ID.
- **Zaps ([NIP-57](57.md))**: Users MAY zap `kind:9803` events directly to reward high-signal curation.

## Querying

Because every endpoint uses standard single-letter tags, clients discover connections on standard [NIP-01](01.md) relays:

1. **Connections touching a webpage or external media ID**:
   ```json
   { "kinds": [9803], "#r": ["https://example.com/article-a"] }
   { "kinds": [9803], "#i": ["youtube:video:dQw4w9WgXcQ", "music:track:artist:title"] }
   ```
2. **Connections touching specific highlights or Nostr events**:
   ```json
   { "kinds": [9803], "#e": ["<highlight-1-id>", "<highlight-2-id>"] }
   ```
3. **Filtered by relation type (useful for fact-checking UIs and autonomous agents)**:
   ```json
   { "kinds": [9803], "#r": ["https://example.com/article-a"], "#l": ["contradicts", "cites"] }
   ```

## Examples

### 1. Directed Edge: Video Clip Contradicting an Article Highlight (via `kind:39803` Epistemic Pack)

```json
{
  "kind": 9803,
  "content": "In this follow-up interview six months later, the author directly walks back the claim highlighted in the original essay.",
  "tags": [
    ["e", "a1b2c3d4...video-clip-9802-id", "wss://relay.example", "from", "1111...author-pubkey"],
    ["e", "e5f6a7b8...article-hl-9802-id", "wss://relay.example", "to", "2222...author-pubkey"],
    ["i", "youtube:video:dQw4w9WgXcQ", "https://www.youtube.com/watch?v=dQw4w9WgXcQ", "context"],
    ["r", "https://example.com/original-essay", "context"],
    ["L", "39803:<vocab-author-pubkey>:epistemic"],
    ["l", "contradicts", "39803:<vocab-author-pubkey>:epistemic"]
  ]
}
```

### 2. Cross-Platform Music Edge (NIP-73 External IDs + `kind:39803` Vocabulary)

```json
{
  "kind": 9803,
  "content": "The main synth riff at 1:12 is a direct sample of the chorus from this 1979 track.",
  "tags": [
    ["i", "isrc:USRC17607839", "https://tidal.com/browse/track/48337450", "from"],
    ["i", "isrc:GBAYE7900123", "https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT", "to"],
    ["L", "39803:<vocab-author-pubkey>:music-annotation"],
    ["l", "samples", "39803:<vocab-author-pubkey>:music-annotation"]
  ]
}
```

### 3. N-Way Hyperedge (Ordered Research Trail)

```json
{
  "kind": 9803,
  "content": "Read/watch these three pieces in order to understand how outbox relay routing works in practice.",
  "tags": [
    ["title", "Outbox Model Deep Dive"],
    ["r", "https://github.com/nostr-protocol/nips/blob/master/65.md", "member"],
    ["e", "99887766...podcast-clip-9802-id", "wss://relay.example", "member", "3333...pubkey"],
    ["a", "30023:4444...pubkey:outbox-lessons", "wss://relay.example", "member"],
    ["L", "relation"],
    ["l", "trail", "relation"],
    ["t", "nostr"],
    ["t", "outbox"]
  ]
}
```

### 4. Extensible Relation Vocabulary Pack (`kind:39803`)

```json
{
  "kind": 39803,
  "content": "Predicates for open peer review and replication tracking across preprints and published papers.",
  "tags": [
    ["d", "peer-review"],
    ["title", "Open Peer Review"],
    ["description", "Scientific replication, methodological critique, and errata relations"],
    ["rel", "replicates", "directed", "Replicates", "Replicated by", "Independently reproduces the main result"],
    ["rel", "fails-to-replicate", "directed", "Fails to replicate", "Failed replication by", "Attempted replication did not reproduce the result"],
    ["rel", "method-critique", "directed", "Critiques methodology of", "Methodology critiqued by", "Identifies a statistical or experimental flaw"],
    ["rel", "uses-dataset", "directed", "Uses dataset from", "Dataset used by", "Evaluates on the same benchmark or dataset"]
  ]
}
```

A `kind:9803` connection referencing a predicate from that pack:

```json
{
  "kind": 9803,
  "content": "Our 2026 cohort (N=1,200) reproduced the effect size reported in Table 2 within 3%.",
  "tags": [
    ["i", "doi:10.1234/replication.2026", "https://arxiv.org/abs/2601.00001", "from"],
    ["i", "doi:10.1234/original.2021", "https://doi.org/10.1234/original.2021", "to"],
    ["L", "39803:<vocab-author-pubkey>:peer-review"],
    ["l", "replicates", "39803:<vocab-author-pubkey>:peer-review"]
  ]
}
```

## Security and Anti-Spam Considerations

Because `kind:9803` events can attach arbitrary links to any URL or Nostr event, unauthenticated global display is vulnerable to link spam and SEO abuse. Clients SHOULD:

- Filter displayed connections by the user's Web of Trust (e.g., 1-hop or 2-hop follow graph) by default.
- Sanitize all `r` URLs and `i` URL hints (allowing only `http://` and `https://`).
- Avoid auto-loading or fetching remote `r` target URLs without user interaction to prevent IP/referrer leakage.

---

## Appendix: `registry-of-kinds` `schema.yaml` Proposal

```yaml
  9803:
    description: Semantic Connection
    summary: "Directed edge, undirected edge, or N-way hyperedge connecting Nostr events (`e`, `a`, `p`) and/or external media anchors (`r`, NIP-73 `i`) with NIP-32 `L`/`l` relation labels and a plaintext explanation in `.content`."
    in_use: true
    content:
      type: free
    multiple:
      - e
      - a
      - r
      - i
      - p
      - t
      - k
    tags:
      - *etag
      - *atag
      - *rtag
      - *ptag
      - name: i
        next: *external
      - name: L
        next:
          type: free
          required: true
      - name: l
        next:
          type: free
          required: true
          next:
            type: free
      - name: title
        next:
          type: free
          required: true
      - name: t
        next:
          type: free
          required: true
      - name: k
        next:
          type: free
          required: true
  39803:
    description: Relation Vocabulary Pack
    summary: "Addressable vocabulary definition publishing custom relation predicates (`rel` tags with directionality and forward/inverse labels) for use in `kind:9803` Semantic Connections."
    in_use: true
    content:
      type: free
    required:
      - d
      - rel
    multiple:
      - rel
    tags:
      - *dtag
      - name: title
        next:
          type: free
          required: true
      - name: description
        next:
          type: free
          required: true
      - name: rel
        next:
          type: free
          required: true
          next:
            type: constrained
            either:
              - directed
              - undirected
            required: true
            next:
              type: free
              required: true
              next:
                type: free
                required: true
                next:
                  type: free
```
