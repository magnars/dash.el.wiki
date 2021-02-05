# Contents

* [Background](#background)
* [Transition plan](#transition-plan)
  * [GNU ELPA](#gnu-elpa)
  * [MELPA](#melpa)
* [What do I do? (Maintainers)](#what-do-i-do-maintainers)
* [What do I do? (Users)](#what-do-i-do-users)

# Background

The `dash-functional` package comprised a collection of handy combinators, i.e., higher-level functions that manipulate and compose other functions.

The package was split off from `dash` due its reliance on [`lexical-binding`](https://www.gnu.org/software/emacs/manual/html_node/elisp/Lexical-Binding.html), which required Emacs version 24 or later.  See issue [#45](https://github.com/magnars/dash.el/issues/45).

Now that `dash` itself depends on Emacs version 24 or later, there is no longer a need to keep the two packages separate, and the functionality provided by `dash-functional` can and should be absorbed by `dash`.  See issue [#356](https://github.com/magnars/dash.el/issues/356).

# Transition plan

All the definitions in `dash-functional` will be **moved** (not copied) into `dash`, and will be replaced with a deprecation warning.

The first release of `dash` to contain all definitions from `dash-functional` will be version `2.18.0`.

For backward compatibility, `dash` will [provide both named features](https://www.gnu.org/software/emacs/manual/html_node/elisp/Named-Features.html) `dash` and `dash-functional`.

### GNU ELPA

Historically, GNU ELPA distributed both libraries `dash.el` and `dash-functional.el` under the `dash` package, so no special considerations are required other than the transition plan outlined above.

### MELPA

Since MELPA has historically distributed `dash-functional` as a separate package, with its own set of dependent packages, a transitional but deprecated `dash-functional` package must continue to exist for backward compatibility.

This will be achieved by freezing an upcoming `dash-functional` version `1.3.0` and continuing to serve that.  This transitional package will cease to be maintained, and its commentary will advise switching to `dash` version `2.18.0` or later instead.

# What do I do? (Maintainers)

If you are a maintainer of a package that depends on `dash-functional`, then you should update your package to instead depend on `dash` version `2.18.0` or later.

This is usually achieved by updating your [`Package-Requires`](https://www.gnu.org/software/emacs/manual/html_node/elisp/Library-Headers.html) library header.  For example, if the header currently lists something like the following:

```el
;; Package-Requires: ((dash "2.0.0") (dash-functional "1.2.0"))
```

then it should be updated as follows:

```el
;; Package-Requires: ((dash "2.18.0"))
```

Any calls to `(require 'dash-functional)` or similar should be removed from your package, and replaced with `(require 'dash)`.

# What do I do? (Users)

If you use any packages that still depend on `dash-functional`, either directly or indirectly, then you will have to wait until all of them have transitioned away from it before you can remove it.  See [`(info "(emacs) Package Installation")`](https://www.gnu.org/software/emacs/manual/html_node/emacs/Package-Installation.html#index-package-requirements).

You are encouraged to bring up this issue with the maintainers of said packages, for example by reporting it on their issue tracker, so that they may transition away from `dash-functional` sooner.