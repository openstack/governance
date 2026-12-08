=====================================================================
 2026-11-10 Use case for the addition of Rust as a supported language
=====================================================================

Introduction
------------

Following the process outlined in the Requirements for language additions to
the OpenStack Ecosystem [2]_, this resolution presents the formal use-case
analysis (Step 1) for allowing Rust in a new OpenStack deliverable: an
identity and access management (IAM) service. It is a new service with its
own name and, once it meets the requirements for new projects, its own
project team. It does not replace Keystone. Python Keystone, its team and its
stable branches stay as they are, and API compatibility with Keystone is a
goal of the new service rather than a change to Keystone itself.

This framing is a response to the concerns raised in the discussion of the
earlier proposal, which presented the work as a rewrite of Keystone. It is
chosen so that the proposal can be adopted at all, and the disadvantages of
that choice are accepted. Without a declared succession there is no committed
coexistence and migration strategy, and the new service starts without the
standing of the official identity service. Presenting a separate new service
removes the objections to replacing Keystone: Keystone, its team and its
stable branches stay untouched. The question of succession, together with the
migration path that goes with it, is left to be decided separately and later,
on the basis of how the new service performs in practice.

The use case is deliberately narrow. It covers one service, not an
ecosystem-wide commitment to Rust: no common Rust libraries equivalent to
oslo, and no expectation that any other project adopts Rust. The "why" for
this service is presented below; the "how" (toolchain, packaging, CI, release
and stable-branch handling) is Step 2, and the preconditions that must be met
before anything is released are listed explicitly in this document.

The prototype of this service, Keystone-RS, already exists and was discussed
on the mailing list starting May 11, 2026 [1]_.

Technical requirements
----------------------

An identity service sits on the path of every API request in an OpenStack
cloud and holds the most sensitive material in it: signing keys, credentials
and the authorization state of every user. The requirements below are the ones
that, taken together, make the choice of implementation language relevant for
this service in particular. They apply much less to the other OpenStack
services.

Transport-Level Identity and Zero-Trust Requirements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Zero-trust deployments assume that a network position proves nothing and that
every credential is bound to the party that holds it. For an identity service
this has concrete consequences at the transport layer:

* certificate-bound access tokens [4]_ and proof-of-possession of tokens at
  the HTTP layer [5]_, so that a stolen token cannot be replayed by another
  party;
* mutual TLS between services and with clients, with the client certificate
  becoming part of the authentication decision;
* workload identities such as SPIFFE [6]_ for service-to-service
  authentication.

All of these need the identity service to see the TLS session itself: the peer
certificate, the negotiated parameters and the channel binding. Keystone is
today deployed behind a separate TLS-terminating proxy or web server. A proxy
can forward the client certificate to the application in a header or an
environment variable, but then the application has to trust the proxy and the
network segment between them to deliver the value unchanged. That is trust in
the perimeter, which is exactly what a zero-trust deployment sets out to
remove: the party that makes the authentication decision should verify the
credential and its binding to the connection itself, not receive the result
from an intermediary. An identity service that terminates TLS itself, as part
of its normal request handling rather than as a side component, is therefore a
requirement of this use case and not an optimization.

A small test of mutual TLS 1.3 termination (ECDSA P-256 certificates, required
client certificate) measured the cost of doing this inside the application. The
Python side is aiohttp on uvloop using the standard ``ssl`` module (OpenSSL),
the Rust side is axum on tokio using rustls. Each server ran alone in a
Kubernetes pod limited to one CPU, and was loaded with k6 from a separate pod
at 16, 64 and 256 concurrent clients. The endpoint either returns a constant,
or verifies an ES256 token and compares its ``x5t#S256`` confirmation claim
[4]_ with the hash of the peer certificate of the connection. The figures are
indicative: one run per step on one cluster, and the scripts are not
published. The results per CPU were:

* new connection per request (a full handshake with client certificate):
  about 1.0-1.1 thousand requests/s in Python and 3.6-3.9 thousand in Rust;
* requests on established connections that verify a token and check the
  certificate binding: about 10-12.5 thousand requests/s in Python and 19-22
  thousand in Rust;
* memory: about 35 MiB in Python and 5 MiB in Rust with no connections, and
  about 71 KB against 35 KB for each idle client-certificate connection.

The cryptographic work is the same in both, so the factor of two to four comes
from the surrounding code and runtime, not from the algorithms. The
measurement does not compare either implementation with a dedicated TLS
terminator such as Apache or HAProxy, which are written in C and are expected
to be faster than both. It shows what it costs to terminate TLS in the
application, which is what the requirement above demands, and that Python can
do it at a higher cost per core.

In-Process Cryptography and Key Handling
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The new service has to do a large amount of cryptographic work as part of
every authentication: token signing and verification, key rotation, JWT and
JWK handling for a native OAuth2/OpenID Provider, public-key
challenge-response for WebAuthn on each authentication attempt, and the
validation of attestation reports. None of this exists in Keystone today:
OIDC is only available through an external relying-party module, and
WebAuthn is not supported.

Python is not slow at the cryptographic primitives themselves. The
``cryptography`` library delegates them to native code. The limits are in what
surrounds them:

* every call across the Python/native boundary creates and converts Python
  objects, copies buffers and wraps results again. For a large payload this
  is negligible. An authentication request makes many small calls (parse,
  verify, hash, serialize), and the boundary and the interpreter-level glue
  add overhead on top of the cost of each primitive on every one of them;
* the glue itself (claim parsing, validation and the orchestration of each
  request) runs in the interpreter, in the same place as the key material;
* a managed runtime offers no reliable way to guarantee that key material is
  erased from memory when it is no longer needed, nor to keep secret and
  public data in distinct types. Rust provides libraries and type-level
  support for zeroizing secrets and for keeping them out of logs and debug
  output.

Erasing key material after use limits what an attacker obtains from a memory
disclosure. Signing keys, token-encryption keys and passwords stay readable in
freed memory, swap and core dumps until something overwrites them. A bug that
leaks process memory, a crash dump sent to a support channel or a snapshot of
a virtual machine then exposes keys that were no longer in use. Erasure is
defense in depth: it does not prevent the first leak, it shortens the lifetime
and reduces the scope of what leaks. Python cannot provide it for secrets held
in the interpreter: immutable ``bytes`` and ``str`` objects cannot be
overwritten, and copies made by parsing, encoding and logging are not tracked,
so the lifetime of the secret is decided by the garbage collector and not by
the application. Rust libraries can overwrite the value they own when it is
dropped. Copies made by moves, reallocation or the stack are not covered
unless the type is designed for it, so the property needs care in Rust too,
but the application can provide it.

Erasure is not a baseline expectation of IAM products today, and no
identity-specific regulation is known to require it of the application. It
becomes a requirement for deployments that seek a cryptographic-module or
product evaluation: FIPS 140-3 (ISO/IEC 19790) requires a validated module to
zeroize plaintext secret and private keys and other sensitive security
parameters, and Common Criteria evaluations that claim cryptographic key
destruction (FCS_CKM.4) require it of the evaluated product. An application
that delegates all key handling to a validated module, such as an HSM, a KMS
or a FIPS provider, inherits the property from it. Where the application holds
keys in its own memory and falls within the evaluation boundary, it has to
provide the property itself, and then the language decides whether it can.
Keystone loads its Fernet and JWS keys from key repositories on disk into the
Python process. This is not a statement that Keystone is non-compliant today.
It is the reason the new service is designed so that erasure is possible for
the operators who need it.

Hardware-Rooted Keys and Attestation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Deployments with strict key-protection requirements must keep signing keys in
an HSM, reached through PKCS#11, or seal them to a TPM so that they are
released only to a process in a known state. The new service is designed around
key handles, so that the same code path signs with a software key, a key held
by a KMS or an HSM key. That design choice is independent of the language, and
Python can call PKCS#11 and TPM libraries as well: bindings exist for both in
Python and in Rust. With a key that never leaves the device, the zeroization
argument above no longer applies to that key. The language matters in three
narrower places:

* **Process model and PKCS#11.** PKCS#11 keeps process-global state
  (``C_Initialize``) and works through a limited number of stateful sessions,
  and sessions generally cannot be shared across a fork. A Python
  deployment scales by multiplying worker processes, so every worker
  initializes the library and opens and authenticates its own sessions, and
  HSMs commonly limit sessions or licence them per client connection. A single
  Rust process serves all requests from one session pool shared between
  threads, and the ``Send`` and ``Sync`` rules make the sharing of session
  handles a compile-time property. This is the process-bound scaling argument
  of the resource model section with a hardware cost attached;
* **Binary measurement.** A statically linked binary has one digest, and it
  covers exactly the code that runs. It can be recorded in a TPM measurement
  (a PCR or IMA log), used as a workload selector for SPIFFE [6]_, or made
  part of the policy under which a sealed signing key is released, so that the
  key is available only to that exact binary. The digest of a container image
  of an interpreter application covers all files in the image, including
  modules that are never loaded, and does not identify the code that is loaded
  at run time;
* **Parsing attestation evidence.** The service has to accept TPM quotes and
  virtual-TPM, SEV-SNP and TDX reports from the workloads it authenticates.
  These are binary, often CBOR or COSE encoded, and come from peers that are
  not yet trusted. Rust has typed parsing crates for these formats and
  expresses their structure in types. Python mostly wraps native libraries or
  parses by hand.

None of this has been measured. The claims are about mechanisms, and support
for particular HSM models, TPM versions and attestation formats is part of the
Step 2 evaluation and of the service's own test plan.

Resource Model, Latency and Load
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Operators of large deployments report latency and load problems with Keystone
on a continuing basis, and an identity service is where they show up first
because every other request depends on it. The sizing this use case targets
is an identity service that sustains several thousand requests per second and
scales easily as that load grows. For comparison, in the load test below a
single Keystone-RS pod with 24 CPUs sustained about 3400-3600 requests/s
without password logins, while a Keystone pod of the same size stayed at about
500 requests/s with and without logins, and only its latency grew with the
load.

Waiting for the database or the network is not the issue: it can be handled
well with asynchronous I/O in any language, and an asynchronous rewrite of
Keystone in Python is expected to improve it. Whether Python can reach this
load with more worker processes is not shown by the load test below, where its
throughput stayed flat at 24 processes. The question is the cost per request
and how that cost scales, which is expected to be determined by the work that
is bound to the CPU and to the process:

* CPU-bound work (signature creation and verification, password hashing,
  claim processing and policy evaluation) runs on the thread of the
  interpreter and holds up every other request that thread would serve.
  Moving it elsewhere means a thread or process pool with its own
  serialization and scheduling cost. In Rust the same work runs on a pool of
  threads inside a single process;
* capacity in Python is added by running more worker processes. Each one
  carries its own interpreter, its own imported code and its own in-process
  state, so memory use grows with the number of workers. A Rust process uses
  all cores with one copy of them.

A small test of the authentication hot path shows how much of this cost comes
from the code around the cryptography. It is not Keystone and does not replace
the load test below. The Python side is Starlette on uvicorn with uvloop and
asyncpg, verifying the token with ``cryptography``. The Rust side is axum on
tokio (one worker thread) with ring and sqlx. Both ran in a pod limited to one
CPU against the same PostgreSQL pod, and were loaded with k6 at 16, 64 and 256
concurrent clients. The two endpoints verify an ES256 token with claim parsing,
and do the same verification followed by two database queries (user and role
assignments) and the construction of the response. The figures are indicative:
one run per step on one cluster, and the scripts are not published. Per CPU,
Python reached about 10 thousand requests/s on token verification and 5.5
thousand on the full validation, and Rust reached about 23-25 and 11-13
thousand. The resident memory under load was 27-36 MiB in Python and 9-11 MiB
in Rust. The primitive is the same native code in both cases, so the
difference of about 2-2.5 times in throughput and about 3 times in memory is
the cost of the interpreter-level glue and of the boundary described above. It
is measured per core and does not include the effect of running several worker
processes, each with its own caches.

The Keystone-RS prototype has been load tested against Keystone. The scripts,
the methodology and the complete results are published with the project [7]_
and are not repeated here. Both implementations ran as a single pod with 24
CPUs on a single-node Kubernetes cluster, against the same PostgreSQL.
Keystone ran under uwsgi with 24 single-threaded processes and one memcached
shared by all of them; Keystone-RS ran as one process. The load is generated
over the ``/v3`` API with a default mix of 75% token validation, 13% admin
reads, 3% password logins and the rest role assignments and other operations.
The comparison metric is the number of virtual users at which the 95th
percentile of the latency reaches 500 ms.

With the default mix, Keystone-RS reached that point at about 719 virtual
users against about 188 for Keystone, and served about 3.8 times the
requests per second (about 1955 against 515). Without password logins, which
cost far more CPU than any other operation independent of the programming
language, it reached about 1667 virtual users against about 187, which is 8.9
times more. Keystone-RS served 3400-3600 requests/s at 600 to 2100 users
without a failed request. Python Keystone failed about 2% of requests (HTTP
500 and 502) under load, and its throughput stayed at about 500 requests/s
regardless of the number of users and of whether logins were in the mix; only
the latency rose.

The memory differs even more. An idle Keystone pod with 24 processes used about
2.7 GiB, against about 260 MiB for Keystone-RS with the policy engine in the
process, which is about 10 times less, and about 155 MiB with an OPA sidecar
(the memory of the sidecar is included in the pod figure), which is about 17
times less. The engine is a choice of the operator: the in-process engine needs
no additional component to deploy, and the sidecar gives the smaller
footprint, but the throughput and latency are the same within the run-to-run
noise, so the engine does not explain the difference.
Under load Keystone-RS grew with connections and in-flight requests, not with
the number of workers, and stayed below a quarter of the idle Keystone figure.
The memory of Keystone did not change when its cache was disabled, which
shows that it is dominated by the 24 worker processes and not by the cache.
This is the duplication described above, measured on the real service.

The two sides are not equal in one respect that favors Keystone. It ran with
its token and assignment cache enabled in memcached, while Keystone-RS has
deliberately no cross-request cache and issues about 14 queries for every token
validation. To measure the cost of that cache, a diagnostic run at 20 and 50
users was made with the Keystone cache disabled, which is not a recommended
topology. Keystone without the cache served about 30 requests/s, against about
650 with the cache, so the cache is what keeps Keystone usable under load, and
the comparison above is against that best case. Without the cache the gap is
more than 50-fold. This number is not used as the claim of this resolution,
because operators do run the cache, but the cache is a trade-off and not a
free optimization. Cached tokens and assignments give no guarantee of
immediate revocation: the cache of Keystone is not the one of
keystonemiddleware, so a revoked token can stay active on the middleware
side. A distributed cache across regions is not practical in a multi-region
deployment. An external role assignment backend cannot tell Keystone about
assignments changed outside of it, so the cache cannot be invalidated.
Invalidation is also hard to get right. These points argue for running without
the cache, which the numbers show Keystone cannot do under load, while the
design of Keystone-RS has no cross-request cache to invalidate. Only these two
load levels were run without the cache, so no capacity at the 500 ms limit
exists for it.

The results are a single run per step on one development machine, and the load
generator shares that machine with both services and the database. They are
relative figures, not a capacity statement for any deployment. The two services
do not serve identical APIs, so the load is limited to the ``/v3`` operations
both implement. The causes of the Keystone failures and of its flat throughput
were not investigated, so the load test shows the size of the gap, not which of
the mechanisms described above causes it. The only measurement that isolates
the cost of the interpreter-level code is the comparison of the authentication
hot path (Starlette against axum) earlier in this section. It does not run
Keystone, so what a complete asynchronous rewrite of Keystone would reach has
not been measured.

Multi-Region Operation
~~~~~~~~~~~~~~~~~~~~~~

Multi-region deployments are a frequent concern of operators. Keystone is
designed around a single central database, and many operators are not willing
to span that database across geographic locations, because of the latency, the
failure modes and the operational risk it brings to the one service every
region depends on. The complexity of such a deployment is not removed by
avoiding it: today it is left to the operator, who has to assemble and operate
a stretched database under a service that knows nothing about regions.

The approach of the Keystone-RS prototype is to move that complexity into the
service, where it is defined, tested and maintained once for every deployment,
instead of being rebuilt by each operator. The service keeps state local to a
region and replicates it between regions with a replicated state machine based
on the Raft consensus protocol. This is a trade-off and not a free gain. It
adds a consensus protocol to the service, which the team carries, and the
latency of writes and the behavior during a partition between regions are
properties of the design that are not settled by this document.

The language matters here in the same way as in the resource model above. Raft
needs a continuous, high-throughput exchange of messages between the nodes
(leader election, log replication and snapshots), usually over gRPC, and the
nodes must apply them while serving the normal request load. This is possible
in Python, but the protocol work runs next to the request handling in the same
process. Rust runs it on the thread pool, where in Python it would compete with
the requests for the interpreter thread or need additional processes. This is a
statement about the mechanism and about the effort, not a measurement.

Authorization Logic Correctness
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Identity services are mostly state machines over credentials, trusts, scopes,
roles and token types, and correctness depends on every combination being
handled. Rust's sum types and exhaustive ``match`` expressions make an
unhandled variant a build failure, and ``Option<T>`` forces the "no value" case
to be handled wherever a value is read, so a missing branch becomes a build
failure unless a catch-all arm is written deliberately. This does not make an
implementation correct: logic errors remain possible in any language, and a new
implementation needs the same review, tests and security handling as the
existing one. It moves one class of omissions from review to the compiler.

Supply-Chain Traceability
~~~~~~~~~~~~~~~~~~~~~~~~~

The EU Cyber Resilience Act [3]_ places software bill of materials (SBOM),
third-party component due diligence and vulnerability-handling obligations on
manufacturers of products with digital elements. Those obligations fall on
downstream vendors and distributors of OpenStack, not on the upstream
community, and the Act does not mandate a language. They matter here because
an identity service is the first component auditors and customers examine.
Keystone is classified as an important product (class I) under the Act, with
the stricter conformity assessment that comes with it, and operators in the
EU already ask for evidence of exactly what is running in production, not
only of what was built.

Python dependencies are resolved dynamically at import time, and lock files
govern what is *installed*, not what is *loaded*, including system libraries
and native libraries bundled in wheels. An SBOM for a Python application is
therefore dependable when the environment is frozen, in practice a container
image, and less so for package-based or virtualenv deployments. A Rust binary
has a dependency graph fixed at build time (``Cargo.lock``), which can be
embedded in the binary, exported as a standard SBOM and checked against the
RustSec advisory database. The running process can inspect itself and report,
or as a deployment choice refuse to start with, a known-vulnerable component,
which gives an auditor evidence about the artifact that is actually running.

This has a cost. Because dependencies are compiled in, fixing a vulnerable
one requires rebuilding and redeploying the affected binary. The rebuild and
release process required for that is one of the Step 2 preconditions below.

Proposed solution
-----------------

The proposal is to allow Rust in a new IAM deliverable, scoped as described in
the introduction. How it is delivered (a standalone binary, a binary wrapped
in a Python distribution, or a library embedded through PyO3) is not decided
here and is part of Step 2.

Step 2 preconditions
~~~~~~~~~~~~~~~~~~~~

Nothing from the new service is released as an official deliverable until the
following are in place:

* a policy on which Rust compiler versions are supported, aligned with the
  versions shipped by the distributions OpenStack supports;
* a decision on what is published (source tarballs, crates, binaries) and
  how it is produced from the release tooling;
* crate mirroring, caching or vendoring for the gate, so jobs do not fetch
  dependencies from the internet;
* a policy for locked and vendored dependencies on stable branches, and a
  process for re-releasing a stable branch when a locked dependency receives a
  security fix;
* a Project Testing Interface for Rust, CI job templates and devstack
  integration, built together with the OpenDev administrators and the TaCT
  SIG;
* an agreed process with the Vulnerability Management Team for coordinating
  reports and embargoed fixes for the Rust code.

The service will not be described as production-ready until it has gone
through a soak period with criteria agreed with the TC.

Community cost
--------------

Adding Rust introduces a second compiled-language toolchain. This use case
does not assume that new people or other teams will absorb the cost. It is
carried by the Keystone team, which builds up the new project:

* the Keystone team creates and maintains the new service. Keeping at least
  part of the same staffing on both code bases is deliberate and is what
  keeps the new service compatible with Keystone's API and behavior;
* the team establishes the CI and the Project Testing Interface for Rust,
  and evaluates whether mirroring or vendoring of crates is necessary and
  what the options for it are, working with the OpenDev administrators and the
  TaCT SIG on the outcome;
* the team works with the release team to align the release process of the
  new service with the existing one, including the rebuild and re-release
  process for stable branches described in the Step 2 preconditions;
* vulnerability handling stays with the team that owns the code. Today the
  Keystone team fixes Keystone vulnerabilities. The VMT may also evaluate
  reports and their impact, but vulnerabilities in the IAM area are complex
  and need deep domain knowledge, which makes it hard for the VMT to assess
  every one of them properly. The team therefore supports the VMT by
  explaining the code and evaluating the reports and their impact, while the
  VMT coordinates disclosure. The same split applies to the new service, and
  the team works with the VMT to adapt the process to a Rust code base;
* the two code bases are expected to compete for the same maintainers' time.
  This is a real cost, accepted by the sponsoring team, and the reason the
  scope is limited to a single service;
* nothing is asked of the infra, QA, release or VMT teams before Step 2 is
  agreed with them, and no ecosystem-wide Rust tooling is a precondition of
  this Step 1 approval.

Conclusion
----------

Part of the OpenStack community, at least the Keystone team and some
operators, believes that the requirements detailed above (transport-level
identity for zero-trust deployments, in-process cryptography and key
handling, hardware-rooted keys and attestation, a resource model suited to the
latency and load of an identity service, multi-region operation,
compile-time handling of authorization states, and supply-chain
traceability) satisfy the criteria for Step 1 of the language addition
process for a new IAM service. The load test of the prototype [7]_ supports
the resource-model requirement: at the same CPU allocation and 500 ms latency
limit it served about 3.8 times the requests of Keystone, which ran with its
cache enabled, and used about 10-17 times less memory when idle, depending on
the policy engine. With TC approval, the project can move to Step 2: the
preconditions listed above, agreed with the release team, the VMT, the TaCT
SIG and the OpenDev administrators.

References
----------

.. [1] https://lists.openstack.org/archives/list/openstack-discuss@lists.openstack.org/thread/WMU4UOOTE2LGJXVRVNQ23VOG4N3WBL57/
.. [2] https://governance.openstack.org/tc/reference/new-language-requirements.html
.. [3] https://eur-lex.europa.eu/eli/reg/2024/2847/oj
.. [4] https://datatracker.ietf.org/doc/html/rfc8705
.. [5] https://datatracker.ietf.org/doc/html/rfc9449
.. [6] https://spiffe.io/docs/latest/spiffe-about/overview/
.. [7] https://openstack-experimental.github.io/keystone/contributor/memory-comparison.html
