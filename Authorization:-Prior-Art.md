The goal of this page is to form a template for gathering information on prior art on a particular topic to guide the design of LWS. See [here](https://github.com/w3c/lws-protocol/issues/18) for a tracker of research topics and leads.

Prior art SHOULD include:
 - Points in the existing Solid Specification where the topic is discussed (e.g., WAC, ACP).
 - Surrounding specifications (e.g., SAI).
 - Non-Solid, including appropriate W3C and non-W3C specifications that address a similar topic.
 - Lessons from implementations of the current Solid specification (as pointers to existing discussions rather than text here)
 - Non-Solid technical implementations that we may wish to (1) learn from (2) afford for or (3) bring into LWS to standardize with (e.g., AWS or GDrive).
 - Research write-ups (e.g. academic papers) on the topic

Topic Lead: Wouter Termont

---

# Existing work in the context of Solid

## Web Access Control & Access Control Policy

The [Solid Protocol](https://solidproject.org/TR/protocol) requires Solid (resource) servers to conform to the [Web Access Control](https://solidproject.org/TR/wac) (WAC) and/or the [Access Control Policy](https://solidproject.org/TR/acp) (ACP) specifications, and clients to conform to both.

WAC expresses authorization conditions using Access Control List (ACL) resources. ACP similarly describes access policies in similar Access Control Resources (ACRs). Both types of meta-resources are managed together with their associated resources by the **resource server**\*, and changes require client applications to have resource-level control access and modify the control expressions themselves, using the applicable language (WAC or ACP). 

A SolidLab [whitepaper](https://solidlab.be/wp-content/uploads/2024/11/User-Managed-Access-Whitepaper.pdf) criticizes that this creates a hard coupling between resource host and authorization provider, and assumes a read-write symmetry -- which restricts access control to hierarchical (document-based) domains, and tightly couples data to applications. Such lack of orthogonality directly goes against the aims of Solid (and the LWS charter).

Furthermore, both languages lack sufficient expressivity for a number of use cases (cf. [[LDB2022](#LDB2022), [WS2024](#WS2024)]):

  > [WAC and ACP] cannot represent more complex rules nor invoke regulation-specific concepts. [[BE2021](#BE2021)]

  > \[They lack] the necessary vocabulary and processes for ensuring transparency and accountability [to deal with] obligations and requirements. [[BE2023](#BE2023)]

  > \[They lack] the granularity and contextual awareness needed to enforce these regulatory requirements. [[LDB2022](#LDB2022)]

## Solid Application Interoperability (SAI)

[SAI](https://solid.github.io/data-interoperability-panel/specification/) partially addresses some issues with WAC/ACP, proposing a more fine-grained policy model based on declarative 'registrations' in a shape language ([SHACL](https://www.w3.org/TR/shacl/), [SHEX](https://shex.io/shex-semantics/)). However, it still relies on WAC/ACP in the backend, and functions more as an interoperability layer on top of them. [[HB2023](#HB2023)] The core of the criticisms referenced above therefore still holds: SAI's policy language lacks the semantic expressivity to express usage control and legal requirements.

## Solid-OIDC

Both Solid (resource) servers and clients must also confirm to [Solid-OIDC](https://solidproject.org/TR/oidc), a slight variation on the OIDC authentication protocol. It is the only interoperable way to prove the user's and client's identity, and in Solid must provide a WebID. Since the verification of the identity, and the evaluation of policies with respect to it, is both done by the resource server (in WAC/ACP), this entails the full disclosure of identity information to the resource server.

Even though OIDC is an authentication mechanism, and Solid's authorization mechanisms (WAC/ACP) directly use its identity tokens (at the resource server), the Solid-OIDC specification actually contains a section on "resource access" which requires the resource server to refer to an (UMA) **authorization server**. This seems to form a contradiction in the suite of Solid specifications.

# Related work outside of Solid

## External specifications

### User Managed Access

Kantara Initiative's [User-Managed Access (UMA) 2.0 Grant for OAuth 2.0 Authorization](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html) is an OAuth 2.0 extension enabling asynchronous and delegated multi-user access control with dynamic grant negotiation.

[Federated Authorization for UMA 2.0](https://docs.kantarainitiative.org/uma/ed/oauth-uma-federated-authz-2.0-07.html) adds federation over multiple protection domains.

### Authorization for Data Spaces (A4DS)

[A4DS](https://spec.knows.idlab.ugent.be/A4DS/L1/latest/) is a UMA profile addressing some of the issues raised in the SolidLab [whitepaper](https://solidlab.be/wp-content/uploads/2024/11/User-Managed-Access-Whitepaper.pdf). An implementation, including a module to integrate with the Community Solid Server (CSS), is available in [this repo](https://github.com/SolidLabResearch/user-managed-access/).

### ODRL & DPV

... (todo)

### FORCE

... (todo)

## Industry solutions
  
- (Typical) Role-based access control: Role == (Predefined) Permission combination; Group == filter of users
  - [gDrive](https://support.google.com/a/users/answer/12380484?hl=en#access): Fixed roles
    - Groups: Public, my organization, selected users
    - Roles: Manager, content manager, contributor, commenter, viewer
      - Permissions are more granular, but can't customize
    - ID type: local user (+ organizational identifier??)

- Group-based access control (User-defined/Custom permission combinations): No (or weak) pre-defined roles
  - Mastodon: Different models/permissions for user's *power level* and *post visibility*
    - [Post visibility](https://docs.joinmastodon.org/user/posting/#privacy):
      - Group: Public, followers, selected users
        - Additional handling on the *reader*'s side, based on the same permission:
          - Other than "public", there is also "quiet public", which will not be loaded into reader's timestream
          - Reader can filter "site-only" feed (to read only those posts made by users of the same site/instance)
      - Permissions: Read post (and comment/reply)
        - On mastodon, there is no real "comment" that is tight to a post; a "comment"/"reply" is a new post referencing the old post
      - ID type: global user name
    - [Power level](https://docs.joinmastodon.org/entities/Role/): (for admins to manage the site)
      - Permissions: Management power, enabled features, etc
      - ID type: (site-)local user (in database)
  - [Hubzilla](https://hubzilla.org/help/member/member_guide#Permissions):
    - Groups: Public, with access token, authenticated users, authenticated users of the ecosystem (Hubzilla), same-site users, friends (you followed), selected users
    - Permissions: read specific resources, write specific resources, show aggregated content (on my place), comment, send PM, write description (metadata), admin
    - ID type: global user name
  - [Nextcloud](https://docs.nextcloud.com/server/latest/user_manual/en/files/sharing.html):
    - Groups: Public, public with passkey, groups (+ circles), selected users
    - Permission: read, download, write/edit, upload/create, re-sharing
    - ID type: global user name (and local users)
    - Special: Expiry date

## Academic papers

<a name="HB2023"></a>**\[HB2023]**
Bailly, Hadrian; Papanna, Anoop; Brennan, Rob. 2023. Prototyping an End-User User Interface for the Solid Application Interoperability Specification Under GDPR. In: Pesquita, Catia et al. (eds.). The Semantic Web: 20th International Conference, ESWC 2023, May 28–June 1, Proceedings, pp. 557--573. Lecture Notes in Computer Science, 13870. Springer. 10.1007/978-3-031-33455-9_33.

<a name="LDB2022"></a>**\[LDB2022]**
Debackere, Laurens; Colpaert, Pieter; Taelman, Ruben; Verborgh, Ruben. 2022. A Policy-Oriented Architecture for Enforcing Consent in Solid. In: Laforest, Frédérique et al. (eds.). Companion Proceedings of the Web Conference 2022 (WWW '22), pp.516--524. Association for Computing Machinery. 10.1145/3487553.3524630.

<a name="BE2021"></a>**\[BE2021]**
Esteves, Beatriz; Pandit, Harshvardhan J.; Rodríguez-Doncel, Víctor. 2021. ODRL Profile for Expressing Consent through Granular Access Control Policies in Solid. In: Mutharaju, Raghava et al. (eds.). 2021 IEEE European Symposium on Security and Privacy Workshops (EuroS&PW), pp. 298--306. IEEE. 10.1109/EuroSPW54576.2021.00038.

<a name="BE2023"></a>**\[BE2023]**
Esteves, Beatriz; Pandit, Harshvardhan J. 2023. Using Patterns to Manage Governance of Solid Apps. In: Mutharaju, Raghava et al. (eds.). Proceedings of the 14th Workshop on Ontology Design and Patterns (WOP 2023) co-located with the 22nd International Semantic Web Conference (ISWC 2023), pp. 43--55. CEUR Workshop Proceedings 3636. https://ceur-ws.org/Vol-3636/paper5.pdf.

<a name="WS2024"></a>**\[WS2024]**
Slabbinck, Wout; Rojas, Julián Andrés; Esteves, Beatriz; Verborgh, Ruben; Colpaert, Pieter. 2024. Enforcing Usage Control Policies in Solid using Rule-Based Web Agents. Proceedings of the Posters and Privacy Session of the Solid Symposium 2024, pp. 109--117. https://ceur-ws.org/Vol-3947/short15.pdf.