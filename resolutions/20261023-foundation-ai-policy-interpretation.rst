=========================================================
 2026-10-23 OpenInfra Foundation AI Policy Interpretation
=========================================================

The `OpenInfra Foundation AI policy`_ serves as the primary legal
policy for AI usage in OpenStack. The OpenStack Technical Committee
accepts that policy but acknowledges that it is written at a
high level and leaves room for interpretation. Defining the
technical contribution process around this policy is the domain
of the OpenStack Technical Committee. Not doing so would
become a barrier contributors must navigate.

This resolution establishes a baseline of expected technical
behaviors for OpenStack contributors when using AI tooling in
OpenStack projects. It also exercises the Technical Committee's
authority over OpenStack's technical contribution process to set
requirements that may be more prescriptive than the OpenInfra
Foundation's guidance.

Responsibility rests with the Project Teams
-------------------------------------------

Responsibility for practicing this policy rests with each
OpenStack project team. Project teams are constituted by
maintainers who are closest to their code base and their
contributors, and they are best placed to judge how AI
tooling serves their work.

The Technical Committee's baseline is a floor and not a
ceiling. Project teams may choose to document additional,
stricter or more detailed expectations for their deliverables,
so long as they don't fall below this baseline, or contradict
the Foundation's policy. When a team has documented their
requirements, contributors are expected to follow them. Where
they haven't, the policy set forth by this resolution applies
directly.

OpenStack project teams have limited bandwidth. Reviewer time
is scarce and a flood of low-quality or poorly-understood
contributions creates strain in our community. Massive
contributions that exceed reviewer capacity create similar
strain, even when they are well made. The Technical Committee
emphasizes that the expertise and trust that maintainers have
built through code review matter. Therefore, project teams
maintain complete authority to reject work that does not meet
their bar, or request changes to be split into human-reviewable
chunks. Contributors must understand and be able to explain
what they propose.

Project teams may clarify expectations and they may require a
more detailed disclosure. They are encouraged to apply higher
quality standards that apply to every contribution regardless
of the use of AI tooling. This "same standards" approach, as
well as the Foundation's policy, does not support a blanket ban
on AI-assisted contributions. Banning AI-assisted contributions
will not prevent AI-assisted contributions, but will discourage
the honest disclosure that this policy relies on.

Project teams that have already adopted their own policies on
AI-assisted contributions are asked to review them against this
baseline together with the Technical Committee. They are not
required to change them without dialogue. Project teams must
not merely ask if AI assistance was used, but must enforce that
an accountable human understands and stands behind their
contribution.

The bar applies to all contributions
------------------------------------

A contribution that uses AI assistance must clear the same bar
as any other contributions. Quality, correctness, style,
security, licensing, test coverage and design must all meet the
project team's expectations.

The disclosure of the AI tooling helps set context for reviewers
but it doesn't itself become a reason to accept or reject a
contribution. The Technical Committee emphasizes that a project
team's rejection of a contribution as not well understood,
tested, or justified is just as authoritative with AI-assisted
contributions as with non-AI-assisted contributions.

A human is at the center of judgement
-------------------------------------

The Technical Committee does not recognize AI tooling to be a
decision maker or an accountable party. Humans are the
contributors. They own judgment about what to propose, what to
merge and how to maintain the software.

With AI-assisted contributions, we require that:

* A human is accountable for every contribution that they
  sign-off under the Developer Certificate of Origin (DCO).
  They must stand behind the contents of the contribution.
* A human understands their contribution and can explain all
  aspects of it during code review, including the design
  principles, the context, and any prompts or background a
  reviewer needs to understand the contribution. "An AI tool
  wrote it" is not an acceptable explanation on its own. This
  is how we adhere to our principles of `Open Design`_ in an
  `Open Community`_ even with AI usage.
* Contributors follow the project team's norms and they engage
  with maintainers' requests, questions and review feedback in
  the same way as for any other contribution.
* Code review is a conversation between humans. While AI
  assistance may be used, contributors must not delegate
  responses to or merely proxy responses from an AI agent.
* Contributors must review each AI-assisted change, and each
  revision of it, before it is uploaded to the code review
  system. Reviewer attention and the Continuous Integration
  system are both shared community resources that should not
  be used as part of an AI agent's unreviewed iteration loops.
  Contributors should test locally where they reasonably can.

Disclosure via contribution commit messages
-------------------------------------------

The OpenInfra Foundation AI policy requires disclosure of
material AI use. The OpenStack Technical Committee requires the
following during such disclosure:

* ``Signed-off-by`` identifies the human contributor or
  contributors who take responsibility for the entire change
  via the DCO. We do not accept contributions that do not use
  this trailer (:doc:`DCO Resolution
  <20250520-replace-the-cla-with-dco-for-all-contributions>`).
  A non-human entity cannot use ``Signed-off-by``.
* ``Co-Authored-By`` identifies a human contributor that has
  worked on the contribution alongside the human author.
  Authorship under the DCO is an assertion that the author has
  the right to submit the work and consents to license it
  irrevocably under OpenStack's license. This is a contractual
  obligation that only a human can fulfill. A non-human entity
  cannot be credited via ``Co-Authored-By``.
* ``Generated-By`` is reserved for output produced by
  automation that is built and maintained by the community,
  such as release tooling, generated configuration, or
  internationalization updates.
* ``Assisted-By`` is the only trailer contributors must use to
  disclose material use of AI tooling in the development of a
  contribution. Material use constitutes assistance in writing
  a portion of the contribution. Trivial usage of AI tooling
  for tasks such as code navigation or simple and mechanical
  autocomplete does not constitute material use. If multiple
  tools were used, list the ones that materially contributed
  rather than every incidental one. The recommended format for
  this trailer is ``Assisted-By: <harness> (<model>)``. Specifying
  the model is optional. The trailer is useful to convey when
  material assistance was involved, but not to account for every
  tool used.

When a contribution is substantially re-worked by human effort
during review, such that AI assistance is no longer material,
it is appropriate to drop the ``Assisted-By`` trailer before
the contribution is accepted.

.. _OpenInfra Foundation AI policy: https://openinfra.org/legal/ai-policy
.. _Open Design: https://openinfra.org/four-opens/open-design/
.. _Open Community: https://openinfra.org/four-opens/open-community/
