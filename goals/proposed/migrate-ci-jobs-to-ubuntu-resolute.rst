=========================================================
Migrate CI/CD jobs to Ubuntu 26.04 LTS (Resolute Raccoon)
=========================================================

For the Indri development cycle :doc:`current tested runtime </reference/runtimes/2027.1>`
Ubuntu 26.04 LTS (Resolute) replaces Ubuntu 24.04 LTS (Noble) as a
tested distribution. This goal is about keeping our testing aligned with that
runtime, not about preferring one distribution over others: wherever we
are currently testing with Ubuntu 24.04 LTS (Noble), we should be testing
with Ubuntu 26.04 LTS (Resolute) instead. We should identify and migrate
the jobs that are currently using Ubuntu 24.04 (Noble).

If failures related to the new distro (Resolute) block project development
progress, then we can help projects either by fixing the code to support
Ubuntu 26.04, or by overriding the nodeset used by such failing jobs and
adding Resolute jobs as non-voting, so that projects can continue using
Noble nodesets until their codebase is fully compatible with Resolute.
Custom jobs that define a nodeset explicitly can be left as they are and
managed by the projects themselves.

Stable branches will keep using their original distro version, handled via
job branch variants.

Grenade jobs on master deploy the N-1 release (2026.1), which runs on Noble,
and upgrade in place on the same node. They are expected to stay on Noble in
this cycle and move to Resolute once N-1 becomes 2027.1.

The 2027.1 testing runtime expects at least one tempest job on Ubuntu 24.04
to verify the SLURP upgrade path from 2026.1, so projects should retain their
Noble coverage where they have it today.

Champion
========

Goutham Pacha Ravi (gouthamr)

Gerrit Hashtag
==============

To facilitate tracking, commits related to this goal should use the
gerrit hashtag::

  migrate-to-resolute

Tracking
========

* https://etherpad.opendev.org/p/migrate-to-resolute

Completion Criteria
===================

#. All official OpenStack projects should test their codebase against
   Ubuntu 26.04 LTS (Resolute Raccoon) on master.

#. At least one tempest job continues to run on Ubuntu 24.04 LTS (Noble)
   for the SLURP upgrade path from 2026.1 to 2027.1.

Current State / Anticipated Impact
==================================

DevStack and Tempest already run platform jobs on Resolute, and the
openstack-zuul-jobs python job templates follow the 2027.1 testing
runtime. The base jobs that others inherit (the openstack-tox family
and the devstack base jobs) still run on Noble; switching those is
the first step. After that, project teams can convert the jobs that
select a nodeset explicitly. Neutron and a few other projects have
already moved their master jobs to Resolute.

Ubuntu 26.04 ships uutils-based coreutils and sudo-rs, which may
surface behavioral differences in jobs and tooling. Known issues
should be tracked on the etherpad so that teams do not debug them
independently.

If the base jobs are not voting on Resolute before the 2027.1 release
candidates, the testing runtime document should be updated to reflect
the actual coverage instead of claiming full tempest testing on
Ubuntu 26.04.
