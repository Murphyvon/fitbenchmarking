.. _guidelines:

################
Coding Standards
################

All code submitted must meet certain standards, outlined below, before
it can be merged into the master branch.  It is the contributor's
job to ensure that the following is satisfied, and the reviewer's
role to check that these guidelines have been followed.
The contributor may wish to make use of git pre-commits to help adhere to
these guidelines. Instructions for using pre-commit are at the bottom of this
document.

The workflow to be used for submitting new code/issues is described in
:ref:`workflow`.

=======
Linting
=======

All pull requests should be compliant with selected `ruff <https://docs.astral.sh/ruff/>`_ rules.
We suggest running code through ruff using the precommit hook before pushing code to github.


=============
Documentation
=============

Any new code will be accepted only if the documentation, written in
`sphinx <https://www.sphinx-doc.org/en/master/>`_ and found in `docs/`,
has been updated accordingly, and the docstrings in the code
have been updated where necessary.

=======
Testing
=======

All tests should pass before submitting code.
Tests are written using `pytest <https://docs.pytest.org/en/stable/>`_.

The following should be checked before any code is merged:

 - Function: Does the change do what it's supposed to?
 - Tests: Does it pass? Is there adequate coverage for new code?
 - Style: Is the coding style consistent? Is anything overly confusing?
 - Documentation: Is there a suitable change to documentation for this change?

=======
Logging
=======

Code should use the logging in ``utils.log``. This uses Python's built in
`logging module <https://docs.python.org/3.12/library/logging.html>`__,
and should be used in place of any print statements to ensure that persistent
logs are kept after runs.

===========
Terminology
===========

**Minimizer** is the preferred term for the algorithm that adjusts the fit
parameters to minimize the cost function. For example, SciPy is a fitting
package and ``trf`` is one of its minimizers. Use **solver** when quoting a
package's own terminology or referring to an API name. See
:ref:`minimizer_option` for the choices available in each package.

The **Jacobian** is the matrix of first derivatives of the model outputs
with respect to the fit parameters. Each row corresponds to one output
and each column to one parameter. For example, for a straight line
:math:`y = a x + b`, the row at :math:`x` is :math:`(x, 1)` for parameters
:math:`(a, b)`. See :ref:`structure` for how controllers use Jacobians and
:ref:`jacobian_option` for how to compute them.

========
Spelling
========

FitBenchmarking consistently uses the American spelling ``minimizer``, both in
code and in documentation. A pre-commit hook,
``.custom_hooks/minimizer_spelling.py``, checks every ``.py``, ``.md``,
``.html`` and ``.rst`` file and reports any line containing a discouraged
alternative.

Where such a word cannot be avoided, add ``# ignore: spelling`` to the end of
the line and the check will skip it. The discouraged word is::

    minimiser  # ignore: spelling

==========
Pre-commit
==========

Pre-commit runs checks at the point of committing code to ensure simple
problems are spotted before running the CI.
This covers sorting imports, fixing indentation, removing trailing whitespace,
checking the linting, and checking the spelling conventions described above.

Pre-commit will be installed as part of Step 4 in :ref:`install_instructions`
but will need to be activated with ``pre-commit install``.

Note that the spelling check runs locally only. It is skipped on pre-commit.ci,
so activating pre-commit is the only way it will be applied to your changes.
