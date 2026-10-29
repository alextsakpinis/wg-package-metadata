# Contact Metadata Analysis

This document analyzes how different package managers handle contact metadata across ecosystems.

## 1. Key findings summary

_TBD after sections 2–7 are finalized._

## 2. Data Collection Overview

This section describes contact declarations, separately exposed registry identities, and available retrieval paths for seven ecosystems. The analysis is based on documentation and implementation evidence checked on 14 October 2026. It does not measure contact coverage, deliverability or verified current-maintainer identity.

### Rust Ecosystem — Cargo

**Contact Information Available:** Partially. The deprecated `package.authors` field in `Cargo.toml` still supports an optional list of names, optionally followed by angle-bracketed email addresses. It is a legacy declaration, not a current-owner directory. The crates.io version-authors handler is deprecated and returns empty `users` and `meta.names` lists for compatibility. That response does not show whether a downloaded crate manifest contains author strings.

crates.io owner records identify registry users or teams. Version records separately identify publishers and audit-action users. The public account and owner representations examined in this analysis do not expose email addresses. A returned login or profile URL should not automatically be interpreted as a GitHub identity: current implementation types deprecate the user `url` and permit a crates.io-profile fallback. An email found by following a public external profile would be enrichment, not a crates.io account-email field.

**API access:** `GET https://crates.io/api/v1/crates/<crate>` supplies crate metadata and related links. Owner links include `/owners`, `/owner_user`, and `/owner_team`. For a selected release, `GET https://crates.io/api/v1/crates/<crate>/<version>` returns a `version` object. Preserve its `published_by` and `audit_actions` separately from owners. These crates.io-specific fields are described by the implementation, not solely by the more limited Cargo Registry Web API specification.

**References**:
- [Cargo Reference — Manifest `authors` field](https://doc.rust-lang.org/cargo/reference/manifest.html#the-authors-field)
- [Cargo Reference — Workspace package inheritance](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-package-table)
- [Cargo Commands — `cargo metadata`](https://doc.rust-lang.org/cargo/commands/cargo-metadata.html), [`cargo owner`](https://doc.rust-lang.org/cargo/commands/cargo-owner.html), and [`cargo package`](https://doc.rust-lang.org/cargo/commands/cargo-package.html)
- [Cargo Reference — Registry Web API](https://doc.rust-lang.org/cargo/reference/registry-web-api.html)
- [crates.io implementation — Deprecated version-authors endpoint](https://github.com/rust-lang/crates.io/blob/main/src/controllers/version/authors.rs)
- [crates.io implementation — Public API types](https://github.com/rust-lang/crates.io/blob/main/crates/crates_io_api_types/src/lib.rs), [crate metadata](https://github.com/rust-lang/crates.io/blob/main/src/controllers/krate/metadata.rs), and [version metadata](https://github.com/rust-lang/crates.io/blob/main/src/controllers/version/metadata.rs)

### Python Ecosystem — PyPI (pip)

**Contact Information Available:** Yes. The canonical Core Metadata fields are `Author-email` and `Maintainer-email`. PyPI JSON exposes them as `info.author_email` and `info.maintainer_email`. They can contain mailboxes with optional display names and multiple addresses. Modern `pyproject.toml` instead declares `authors` and `maintainers` as arrays of `name`/`email` tables. These are optional declarations, not verified registry-account contacts.

PyPI also has Owner and Maintainer account roles. Its current JSON documentation exposes these identities in top-level `ownership.roles` and organization membership in `ownership.organization`, without account email fields. Keep this relationship distinct from the declared contacts: the packaging specification explicitly leaves the exact meanings of `authors` and `maintainers` open to interpretation. An `ownership` response is not evidence of who controlled a historical release at its upload time.

**API access:** Query `GET https://pypi.org/pypi/<project>/json`, or `/pypi/<project>/<version>/json` for a chosen release. Extract declared email fields from `info` and ownership identities separately. PyPI warns that `info` retains the first uploaded metadata for a release and need not match the uploaded files. Inspect artifact Core Metadata when the exact distribution file is the analysis unit.

**References**:
- [Python Packaging User Guide — Core Metadata](https://packaging.python.org/en/latest/specifications/core-metadata/)
- [Python Packaging User Guide — `pyproject.toml` authors and maintainers](https://packaging.python.org/en/latest/specifications/pyproject-toml/#authors-maintainers)
- [PyPI Documentation — Project roles](https://docs.pypi.org/organization-accounts/roles-entities/#project-roles)
- [PyPI Documentation — JSON API](https://docs.pypi.org/api/json/)
- [Python Packaging User Guide — Wheel format](https://packaging.python.org/en/latest/specifications/binary-distribution-format/#the-dist-info-directory) and [source distribution format](https://packaging.python.org/en/latest/specifications/source-distribution-format/)
- [pip Documentation — `pip show`](https://pip.pypa.io/en/stable/cli/pip_show/) and [Python Documentation — `importlib.metadata`](https://docs.python.org/3/library/importlib.metadata.html#distribution-metadata)

### Container Ecosystem — Docker

**Contact Information Available:** Partially. Docker recommends the optional `org.opencontainers.image.authors` label instead of the deprecated `MAINTAINER` instruction. OCI defines that key as free-form contact details, and separately defines an optional top-level image-configuration `author` string. Neither provides a mandatory, separately typed email field. A custom `maintainer` label is a publisher convention, not a standardized substitute.

Configuration labels and OCI annotations are distinct locations: labels are under `config.Labels`, while annotations may be attached to an index, manifest or descriptor. Docker Hub descriptions are separate repository metadata. Base-image labels can be inherited, so a contact string does not necessarily identify the final publisher or the maintainer of every included component.

**API access:** Use `GET /v2/<repository>/manifests/<reference>` on the selected registry. For an index, select the relevant platform manifest, then fetch its configuration using `GET /v2/<repository>/blobs/<config-digest>`. Read the configuration label and optional `author`, and inspect annotation maps separately. Docker Hub additionally documents `GET https://hub.docker.com/v2/namespaces/<namespace>/repositories/<repository>` for descriptions, not a standardized maintainer-email field.

**References**:
- [Docker Documentation — Deprecated `MAINTAINER` instruction](https://docs.docker.com/reference/build-checks/maintainer-deprecated/)
- [Dockerfile Reference — `LABEL`](https://docs.docker.com/reference/dockerfile/#label)
- [OCI Image Specification v1.1.1 — Predefined annotations](https://github.com/opencontainers/image-spec/blob/v1.1.1/annotations.md#pre-defined-annotation-keys) and [image configuration](https://github.com/opencontainers/image-spec/blob/v1.1.1/config.md)
- [Docker Documentation — Annotations](https://docs.docker.com/build/metadata/annotations/)
- [OCI Distribution Specification v1.1.1 — Pulling manifests and blobs](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md#pull)
- [Docker Hub API — Get repository](https://docs.docker.com/reference/api/hub/latest/operations/GetRepository/)
- [Docker CLI — `docker image inspect`](https://docs.docker.com/reference/cli/docker/image/inspect/) and [`docker buildx imagetools inspect`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)

### Go Ecosystem — Go Modules

**Contact Information Available:** No dedicated contact field is defined by `go.mod` or the standard module-proxy metadata. A module path identifies a module and participates in source discovery. It is neither a person identifier nor an email address. This is a statement about the defined metadata interface, not about the presence of contact details in Go projects.

**API access:** A proxy such as `https://proxy.golang.org` serves `/<escaped-module>/@v/<escaped-version>.mod`, `.info`, and `.zip`. Use Go module-path and version escaping, including its uppercase-letter encoding, rather than assuming ordinary URL encoding is sufficient. Documentation inside a module ZIP can be inspected as a separate, document-based contact source. No contact declaration is required by the ZIP format.

**References**:
- [Go Modules Reference — `go.mod` file](https://go.dev/ref/mod#go-mod-file)
- [Go Modules Reference — Module proxy protocol and ZIP files](https://go.dev/ref/mod#goproxy-protocol)
- [Go Modules Reference — Module commands](https://go.dev/ref/mod#module-commands)
- [pkg.go.dev — About the service](https://pkg.go.dev/about)

### JavaScript Ecosystem — npm

**Contact Information Available:** Yes. `package.json` supports `author` and `contributors` person records, with optional email and URL components in object or documented string form. `bugs.email` is an explicit bug-report address. `bugs.url`, or a string-valued `bugs`, is a URL. When `contributors` is absent, npm also documents an `AUTHORS`-file default. These different roles and sources must remain distinguishable.

The registry can return `maintainers` account records and version-level `_npmUser` publisher information, separately from manifest declarations. Its documentation cautions that maintainer metadata is informational rather than an authoritative permission model. Returned names and emails should therefore retain their field and time scope. They do not prove current responsiveness or enumerate every way an organization can control publication.

**API access:** Request `GET https://registry.npmjs.org/<encoded-package-name>` with `Accept: application/json` for full metadata. Select `versions[<version>]`, resolving a distribution tag through `dist-tags` when needed. Read package-level `maintainers` independently from version-level `author`, `contributors`, `bugs` and `_npmUser`. An abbreviated installation response is not a complete contact-metadata response.

**References**:
- [npm Documentation — `package.json` people fields, authors and contributors](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#people-fields-author-contributors)
- [npm Documentation — `package.json` bug-reporting fields](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#bugs)
- [npm Registry — Full and abbreviated package metadata responses](https://github.com/npm/registry/blob/main/docs/responses/package-metadata.md)
- [npm Registry — API reference](https://github.com/npm/registry/blob/main/docs/REGISTRY-API.md)
- [npm CLI — `npm view`](https://docs.npmjs.com/cli/v11/commands/npm-view/) and [`npm owner`](https://docs.npmjs.com/cli/v11/commands/npm-owner/)

### PHP Ecosystem — Composer (Packagist)

**Contact Information Available:** Yes. `composer.json` optionally declares `authors[]` objects with `name`, `email`, `homepage` and descriptive `role` properties, and an optional `support` object. `support.email` is an email channel. `support.issues`, `support.chat` and `support.security` have different purposes. In particular, `support.security` links to a disclosure policy, not necessarily a private submission endpoint.

Packagist maintains package-maintainer accounts separately from per-version author declarations. Its version feed excludes this account information, while the full package API provides it separately. Do not infer that a listed maintainer account has the same address as an author, or interpret an author's descriptive `role` as a registry permission.

**API access:** Use `GET https://repo.packagist.org/p2/<vendor>/<package>.json` for version metadata and the corresponding `<package>~dev.json` for development versions. If the response is marked `"minified": "composer/2.0"`, expand the version list before selecting contacts. `GET https://packagist.org/packages/<vendor>/<package>.json` separately exposes `package.maintainers`. Its documented caching means it is not an instantaneous ownership snapshot.

**References**:
- [Composer Schema — `authors`](https://getcomposer.org/doc/04-schema.md#authors) and [`support`](https://getcomposer.org/doc/04-schema.md#support)
- [Packagist — API documentation](https://packagist.org/apidoc)
- [Composer Metadata Minifier — Documentation](https://github.com/composer/metadata-minifier/blob/main/README.md) and [implementation](https://github.com/composer/metadata-minifier/blob/main/src/MetadataMinifier.php)
- [Composer CLI — `show` command](https://getcomposer.org/doc/03-cli.md#show-info)
- [Composer — Installing untrusted packages safely](https://getcomposer.org/doc/faqs/how-to-install-untrusted-packages-safely.md)

### Perl Ecosystem — CPAN

**Contact Information Available:** Yes. CPAN::Meta::Spec version 2 requires a nonempty `author` list of distribution contacts, which can include successor maintainers, co-maintainers or mailing lists. `Name <email-address>` is preferred, not compulsory. The optional `resources.bugtracker.mailto` holds a plain bug-report email address, while `.web` holds a web URL. A mandatory author list is therefore not a mandatory-email guarantee.

MetaCPAN distinguishes the release's top-level `author` (uploader PAUSE ID), `metadata.author` (distribution contact declarations), and an author-account record's public `email` values. Indexing permissions are another PAUSE relationship. PAUSE documents CPAN forwarding aliases, but deriving an alias from a PAUSE ID is not the same as observing a declared address or confirming current maintainer relevance, successful delivery or privacy.

**API access:** `GET https://fastapi.metacpan.org/v1/release/<distribution>` retrieves the distribution's most recent release according to the API. `/v1/release/<PAUSE-ID>/<release-name>` identifies a specific release. Query `/v1/author/<PAUSE-ID>` separately for account contacts, using the documented uppercase ID. Release `metadata` may be converted by the indexer. Consult the archive's original META file when raw declarations matter.

**References**:
- [CPAN::Meta::Spec — `author` field](https://metacpan.org/pod/CPAN::Meta::Spec#author) and [`resources` fields](https://metacpan.org/pod/CPAN::Meta::Spec#resources)
- [MetaCPAN — API documentation](https://github.com/metacpan/metacpan-api/blob/master/docs/API-docs.md)
- [MetaCPAN implementation — Release metadata](https://github.com/metacpan/metacpan-api/blob/master/lib/MetaCPAN/Document/Release.pm) and [author records](https://github.com/metacpan/metacpan-api/blob/master/lib/MetaCPAN/Document/Author.pm)
- [PAUSE — Operating model, indexing permissions and forwarding aliases](https://pause.perl.org/pause/query?ACTION=pause_operating_model)
- [CPAN::Meta — Loading metadata and validation](https://metacpan.org/pod/CPAN::Meta#load_file)

## 3. Field Analysis

The categories below apply to particular fields and forms, not to an ecosystem's overall trustworthiness. A format can identify an email component clearly without proving who receives it, who currently maintains the package, or whether delivery is private. Optional or deprecated fields are not ambiguous solely because they are optional or deprecated. An ecosystem can consequently occur in more than one category.

### Unambiguously specified

**PyPI:** `authors[].email` and `maintainers[].email` in modern source configuration, and `Author-email` and `Maintainer-email` in Core Metadata, identify email-bearing data explicitly. Preserve declared author and maintainer labels, but not as verified facts about present ownership: their project-level meanings are intentionally flexible. A name-only entry supplies no email channel.

**npm:** Person-object `email` properties and `bugs.email` explicitly identify addresses. The documented person-string form also identifies an email component when present. Retain whether the record represents an author, contributor, bug-report destination, registry maintainer or publisher. Different person roles are not interchangeable merely because the same address appears.

**Composer:** `authors[].email` and `support.email` are dedicated properties. `homepage` and the various support URLs are separately typed resources, not substitute emails. Author `role` is descriptive text rather than a Packagist permission.

**Cargo, documented legacy form:** An optional angle-bracketed email in a conforming `authors` string can be extracted as a declared legacy-author address. The field remains deprecated. It is neither a current-maintainer field nor a complete account-contact source. Deprecation is a lifecycle limitation, not the reason to call its documented email notation ambiguous.

**CPAN, explicit forms:** `resources.bugtracker.mailto` and public author-record `email[]` values explicitly identify addresses, but with different purposes and entity scopes. The preferred `Name <email-address>` author form is also parseable when used. The unrestricted alternatives belong to the next category.

### Ambiguously specified

**Docker/OCI:** The standard `org.opencontainers.image.authors` key has a clear contact purpose but accepts free text rather than typed person/email objects or a universal multi-contact delimiter. The optional configuration `author` and custom maintainer labels likewise require interpretation of their actual contents. Preserve the raw value and exact image location instead of imposing a single person/address structure.

**CPAN, unrestricted author strings:** The `author` list's contact purpose is explicit, but the preferred name/email syntax is not required. Arbitrary organization names or prose cannot automatically be converted to mailboxes. A name-only value means no email was declared in that value. It is not evidence of a broken field or a nonexistent contact elsewhere.

**Document and custom-field fallbacks:** Contact prose in descriptions, README files, comments or non-standard labels has no shared cross-ecosystem extraction contract. Treat its interpretation as separately flagged enrichment rather than standardized contact metadata. A source-host profile can be a discovery step, but it is not itself an email address.

### Unspecified

**Go Modules:** The standard module metadata has no contact field. Contact discovery from source documentation or external profiles is outside that interface. This classification does not claim that Go projects are unreachable or that their observed email coverage is zero.

### Contact identity, purpose, and privacy

**Role and time separation:** Keep declared contacts, publisher/uploader identities, current registry-control records and externally discovered contacts as separate relationships. Match records only with explicit evidence, not display-name similarity. A version selection fixes the declaration being analyzed, but does not turn separately queried ownership or account data into a historical snapshot.

**Privacy:** Record whether a destination is an individual address, support mailbox, mailing list, bug-report system or policy URL. Do not label an email channel private merely because it is email: CPAN explicitly permits mailing-list contacts and PAUSE documents public archived communication. Mark privacy as unknown unless the destination's policy or operation establishes it.

## 4. Data Format Analysis

This section distinguishes a declaration's representation from its storage location and any normalization applied during publication or indexing. Raw source configuration, packaged metadata and current registry records are separate sources of evidence. The notes identify where treating them as identical would lose information.

### Rust Ecosystem — Cargo

- **Data type and contact form:** `package.authors` is a TOML string array with optional angle-bracketed emails. `cargo metadata` exposes the resolved authors array in JSON. Registry owners and publisher/audit identities are separate JSON records rather than additional entries in this author array.
- **Location:** A source workspace may use `authors.workspace = true` and inherit from `[workspace.package]`. Published crates contain a rewritten `Cargo.toml`. Cargo also describes retaining `Cargo.toml.orig`. Resolve inheritance when reading source manifests instead of treating the absence of a literal array as missing author data.
- **Notes:** Record legacy artifact authors independently of queried owners and version actions. The empty deprecated authors endpoint is an endpoint behavior, not an inspection of the archive. Public account serialization is not the same as an authenticated private-user response.

### Python Ecosystem — PyPI (pip)

- **Data type and contact form:** Source person tables map to Core Metadata strings and then to PyPI JSON properties. Core email fields permit mailbox lists with display names. Do not split these naively on every comma. The modern `pyproject.toml` `name` value itself must not contain commas, a constraint distinct from interpreting already-serialized Core Metadata.
- **Location:** Read a wheel's `.dist-info/METADATA` or an sdist's `PKG-INFO` for packaged Core Metadata. Installed metadata is another representation. Source `pyproject.toml` is not guaranteed to be the complete built metadata, particularly when values are supplied dynamically.
- **Notes:** Distinguish uploaded JSON `info` from each distribution artifact. The specification says to omit `Maintainer-email` when it would duplicate `Author-email`. A missing maintainer-specific field therefore does not establish the absence of a declared contact. Store account ownership separately.

### Container Ecosystem — Docker

- **Data type and contact form:** Configuration `author`, `config.Labels` values and OCI annotation values are strings. The top-level configuration `author` is distinct from build-history entries' `history[].author`. Neither should be silently substituted for the image's declared contact label.
- **Location:** Configuration blobs belong to the image artifact. Annotations can sit on indexes, manifests or descriptors. Docker Hub descriptions instead belong to registry repository records. A local configuration inspection does not establish the presence or absence of annotation values at other levels.
- **Notes:** Label inheritance and differing image levels/platforms require retaining the image digest, platform and field path. Do not impose a global precedence between a label, annotation and Hub description without a stated analysis rule. They can represent different scopes.

### Go Ecosystem — Go Modules

- **Data type and contact form:** There is no standardized contact value. Addresses in documentation are text-derived evidence, not fields defined by `go.mod` or the proxy protocol.
- **Location and notes:** A ZIP can supply project files for inspection, while other documentation exists only at the source host. Standard `.info` metadata describes a version, not its contact person. A successful `go mod download` supplies source/cache locations, not evidence that a contact was found.

### JavaScript Ecosystem — npm

- **Data type and contact form:** JSON supports a single `author` person, a `contributors` array, and `bugs` as an object or URL string. Person objects and documented combined strings require different parsing. Track whether contributor information was explicit or obtained through the documented `AUTHORS` default when that provenance is available.
- **Location:** Inspect `package.json` in the selected package tarball or version document. Registry-maintainer and publisher information has a different provenance from package-authored person declarations. Package-level and historical version-level records must not be assumed to describe the same moment.
- **Notes:** Request the full metadata representation. A missing field in the abbreviated installation representation cannot be used as a missing-contact observation. Even JSON-formatted CLI output can apply its own presentation rules. Retain the full API response when exact field shapes matter.

### PHP Ecosystem — Composer (Packagist)

- **Data type and contact form:** `authors` is an array of objects. `support` is an object with purpose-specific properties. Neither an author website nor a policy URL should be parsed as an email. Inspect available `composer.json`, lock/installed records or version metadata, recording which source supplied each value.
- **Location:** Package declarations and registry-maintainer identities occur in different Packagist responses. The `p2` feed serves version data. The full package endpoint supplies `package.maintainers` and is documented as cached for twelve hours.
- **Notes:** Expand delta-minified records in their original order before selecting or sorting versions. Missing properties inherit from the preceding expanded record. `__unset` removes a property, and a changed nested value replaces the previous value rather than being recursively merged. Otherwise an extractor can incorrectly report missing or stale contacts.

### Perl Ecosystem — CPAN

- **Data type and contact form:** Version-2 distribution metadata uses an `author` array of strings and a resources map. `bugtracker.mailto` means a plain email address, not a literal `mailto:` URI. Public author-account emails are a separate array. Metadata describes a distribution, which can supply more than one module.
- **Location:** `META.json` or `META.yml` is the archive declaration. MetaCPAN's release `metadata` can be converted or upgraded, and its normalized `resources` can have a separate representation. Preserve these field paths and the declared metadata version. Do not treat a normalized API structure as the original file.
- **Notes:** `CPAN::Meta->load_file` defaults to lazy validation, which can repair or discard invalid optional data. Keep the original file, report parsing and validation outcomes, and use `lazy_validation => 0` when strict loading is intended. A resulting `as_struct` is a parsed metadata structure, not proof of syntactic email validity or delivery.

## 5. Access Patterns

Prefer parsing downloaded metadata as data, without building, installing or executing the target package. Treat package-manager commands as optional conveniences, not universally inert parsers: Composer explicitly warns that commands can load plugins. The examples below require suitable local tooling and registry access. Their inclusion documents retrieval syntax and does not imply that every command has been executed as part of this analysis.

### Rust Ecosystem — Cargo

- **Direct access:** Read the selected crate's manifest from source or its `.crate` archive. Resolve source-workspace inheritance and preserve the distinction between original and packaged normalized manifests. No compilation is needed to inspect these declarations.
- **CLI access:** In an appropriate local project, `cargo metadata --format-version 1 --no-deps` returns workspace-package metadata, including `authors`. Omit `--no-deps` only when dependency metadata is needed. `cargo owner --list <crate>` instead retrieves registry owner identities.
- **Registry/API access:** Retrieve owner links and selected version records as in Section 2. Treat users, teams, publishers and audit actors according to their returned roles. Do not use the deprecated version-authors endpoint as a contact extractor or infer GitHub emails from crates.io logins.

### Python Ecosystem — PyPI (pip)

- **Direct access:** Inspect packaged Core Metadata or available declarative project configuration. For an installed distribution, `importlib.metadata.metadata(<distribution>)` reads metadata without importing that target package. Do not execute `setup.py` merely to obtain contact fields. Prefer already-built metadata.
- **CLI access:** `python -m pip show <package>` displays selected installed-package metadata, including author information. It neither queries arbitrary PyPI releases nor serves as a complete extractor for all author/maintainer fields.
- **Registry access:** PyPI package pages can display declared author metadata separately from maintainer account links. Use the API or artifact field paths for systematic extraction rather than relying on presentation text to establish account-contact equivalence.
- **API access:** Query the project or release route and keep `info` declarations separate from `ownership`. Retain the version, retrieval time and artifact identity when applicable.

### Container Ecosystem — Docker

- **Direct access:** Inspect a saved image's configuration and any OCI manifests or indexes retained in its layout or archive. Do not run or rebuild the image. Archive/export formats and image stores differ, so an inspection of only one local representation is not a complete check of every remote annotation level.
- **CLI access:** For a locally available image, `docker image inspect <image> --format '{{json .Config.Labels}}'` displays configuration labels. `docker buildx imagetools inspect <image> --raw` retrieves the remote manifest or index, not the configuration labels. Follow the configuration digest separately when needed.
- **Registry access:** Docker Hub repository descriptions are a potential source for prose-based contact discovery. They do not replace image-level contact metadata or prove who currently controls the image's publication.
- **API access:** Fetch the index or manifest and referenced configuration blob with supported media types and required credentials. Choose and record the platform policy for multi-platform images. Filesystem layers are unnecessary when the task is limited to configuration labels and annotation maps.

### Go Ecosystem — Go Modules

- **Direct access:** There is no native contact field to read. Inspect relevant project documents only as explicitly labeled document-based discovery.
- **CLI access:** `go list -m -json <module>@<version>` reports module information. `go mod download -json <module>@<version>` identifies downloaded module/cache files for separate inspection. Neither is a standardized email-contact query.
- **Registry/API access:** pkg.go.dev supports documentation and source discovery, while module proxies serve module files. Neither service defines a standard registry-owner email directory. Source-host profile queries, when used, are external enrichment and must not manufacture addresses from module or account names.

### JavaScript Ecosystem — npm

- **Direct access:** Parse the selected tarball's `package.json` rather than installing or running it. When evaluating source declarations, keep any `AUTHORS`-derived contributors distinguishable where their origin can be established.
- **CLI access:** `npm view <package>@<version> author contributors bugs --json` queries declared version fields. `npm owner ls <package>` is a separate account-ownership query. The command's `author` alias does not mean it reads manifest authorship.
- **Registry/API access:** Request full JSON and encode scoped package names correctly in the request path. Preserve root `maintainers`, selected version declarations and optional `_npmUser` separately. Do not use CLI display strings or an abbreviated response as substitutes for the exact raw contact fields.

### PHP Ecosystem — Composer (Packagist)

- **Direct access:** Parse `composer.json` or already-available lock/installed metadata for the selected package. Reading declarative JSON is preferable to installing the package merely to inspect contact fields.
- **CLI access:** Use `composer --no-plugins --no-scripts show <vendor>/<package>` for an installed package, or `composer --no-plugins --no-scripts show --all <vendor>/<package> <version> --format=json` for a chosen available version. Use a trusted working context. The flags suppress plugin and script execution, not every network or configuration risk. CLI output may omit contact fields, so use manifest or API parsing for a complete field inventory.
- **Registry access:** Packagist package pages distinguish maintainer-account context from package information. The API is preferable for extraction. A public maintainer listing is not a guaranteed email directory.
- **API access:** Expand marked `p2` version arrays before selecting author/support fields. Request the full package endpoint only when account-maintainer data is needed. Record caching and whether the stable/tag feed or development feed supplied the selected version.

### Perl Ecosystem — CPAN

- **Direct access:** Read `META.json` or `META.yml` from the selected distribution, retaining the original bytes and metadata version. Do not run `Makefile.PL` or `Build.PL` merely for contact extraction. Those are not substitutes for preserving published metadata.
- **CLI/library access:** A Perl script can call `CPAN::Meta->load_file($path, { lazy_validation => 0 })` and inspect `as_struct`. Capture failures rather than silently replacing the raw evidence. Opt into repair only as a separate, logged step. Strict loading still does not establish email deliverability or that every nested contact value received the validation the analysis requires.
- **Registry access:** Distribution-contact declarations, uploader identities, author profiles and PAUSE indexing permissions are different relationships. CPAN forwarding conventions may support an explicitly labeled candidate-contact derivation, not an observed metadata field or a guaranteed private mailbox.
- **API access:** Use the release and author routes in Section 2. Starting from a module name, use the module endpoint to determine its distribution/release before fetching release contacts. Preserve raw archive contacts and normalized API contacts separately. Do not merge `author` with `metadata.author`.

## 6. Quality Assessment

### Rust Ecosystem — Cargo

### Python Ecosystem — PyPI (pip)

### Container Ecosystem — Docker

### Go Ecosystem — Go Modules

### JavaScript Ecosystem — npm

### PHP Ecosystem — Composer (Packagist)

### Perl Ecosystem — CPAN


## 7. Transformation Requirements

### Rust Ecosystem — Cargo

### Python Ecosystem — PyPI (pip)

### Container Ecosystem — Docker

### Go Ecosystem — Go Modules

### JavaScript Ecosystem — npm

### PHP Ecosystem — Composer (Packagist)

### Perl Ecosystem — CPAN
