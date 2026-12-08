=========
Releasing
=========

A reminder for the maintainers on how to make a new release.

Releases are published by the ``deploy`` workflow, which builds the package, uploads it to
`PyPI <https://pypi.org/project/qt-async-threads/>`__, creates the ``VERSION`` tag and GitHub
release, and finally merges the release PR.

Choosing the version
--------------------

``VERSION`` follows `semantic versioning <https://semver.org>`__ as ``X.Y.Z`` (e.g. ``0.7.0``).
Tags use the same form, without a ``v`` prefix.

* **Patch** (``Z``): bug fixes only.
* **Minor** (``Y``): new features, or dropping support for a Python version.
* **Major** (``X``): breaking API changes.

Steps
-----

1. Create a ``release-VERSION`` branch from an up-to-date ``main``. The ``release-`` prefix is
   required: it is how the ``deploy`` workflow finds the PR to merge, and without it the merge
   step is skipped.

2. In ``CHANGELOG.rst``, rename the ``UNRELEASED`` section to the version, keeping the title
   underline as long as the title:

   .. code-block:: rst

       0.7.0
       -----

3. Commit as ``Release VERSION``, push the branch, and open a PR against ``main``.

4. Wait for all checks to pass.

5. Start the ``deploy`` workflow from the release branch, manually or via::

    gh workflow run deploy.yml --repo nicoddemus/qt-async-threads --ref release-VERSION -f version=VERSION

   This cannot be undone: PyPI never accepts the same version twice, even after deleting it.
   The tag and release point at the head of the release branch, and the PR is merged only if
   its head is still that same commit, so do not push to the branch while the workflow runs.

6. Check the result, picking the ``deploy`` run when ``gh run watch`` asks for one::

    gh run watch --repo nicoddemus/qt-async-threads --exit-status
    gh release view VERSION --repo nicoddemus/qt-async-threads

   PyPI should list the new version, and the GitHub release should have the wheel and the source
   archive attached.

   If only the final merge step failed, the release itself is already published: just merge
   the PR by hand.
