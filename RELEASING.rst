=========
Releasing
=========

A reminder for the maintainers on how to make a new release.

Releases are published by the ``deploy`` workflow, which runs when a version tag is pushed: it
builds the package, uploads it to `PyPI <https://pypi.org/project/qt-async-threads/>`__ and
creates the GitHub release. The package version comes from the tag itself, via
``setuptools-scm``.

Choosing the version
--------------------

``VERSION`` follows `semantic versioning <https://semver.org>`__ as ``X.Y.Z`` (e.g. ``0.7.0``).
Tags use the same form, without a ``v`` prefix: the ``deploy`` workflow only triggers on tags
matching ``X.Y.Z``.

* **Patch** (``Z``): bug fixes only.
* **Minor** (``Y``): new features, or dropping support for a Python version.
* **Major** (``X``): breaking API changes.

Steps
-----

1. Create a ``release-VERSION`` branch from an up-to-date ``main``.

2. In ``CHANGELOG.rst``, rename the ``UNRELEASED`` section to the version, keeping the title
   underline as long as the title:

   .. code-block:: rst

       0.7.0
       -----

3. Commit as ``Release VERSION``, push the branch, and open a PR against ``main``.

4. Wait for all checks to pass, then merge the PR.

5. Tag the merge commit on ``main`` and push the tag::

    git checkout main
    git pull
    git tag VERSION
    git push origin VERSION

   This cannot be undone: PyPI never accepts the same version twice, even after deleting it.

6. Check the result, picking the ``deploy`` run when ``gh run watch`` asks for one::

    gh run watch --repo nicoddemus/qt-async-threads --exit-status
    gh release view VERSION --repo nicoddemus/qt-async-threads

   PyPI should list the new version, and the GitHub release should have the wheel and the
   source archive attached.
