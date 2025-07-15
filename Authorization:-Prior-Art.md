The goal of this page is to form a template for gathering information on prior art on a particular topic to guide the design of LWS. See [here](https://github.com/w3c/lws-protocol/issues/18) for a tracker of research topics and leads.

Prior art SHOULD include:
 - Points in the existing Solid Specification where the topic is discussed (e.g. WAC/ACP for Authorisation).
   - https://solidproject.org/TR/wac
   - https://solid.github.io/authorization-panel/acp-specification/
 - Surrounding specifications (e.g. the Solid Application Interoperability - SAI - specification for Authorisation).
   - https://solid.github.io/data-interoperability-panel/specification/#authorization
 - Non-Solid, including appropriate W3C and non-W3C specifications that address a similar topic.
 - Lessons from implementations of the current Solid specification (as pointers to existing discussions rather than text here)
 - Non-Solid technical implementations that we may wish to (1) learn from (2) afford for or (3) bring into LWS to standardise with - e.g. the AWS or GDrive permissions systems for Authorisation
   - https://aws.amazon.com/blogs/security/protect-sensitive-data-in-the-cloud-with-automated-reasoning-zelkova/
 - Research write-ups (e.g. academic papers) on the topic

Topic Lead: Wouter Termont


### Non-Solid systems
  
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