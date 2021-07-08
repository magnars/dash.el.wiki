* [X] Triage [open issues](https://github.com/magnars/dash.el/issues) and [pull requests](https://github.com/magnars/dash.el/pulls) for inclusion in release.
* [X] Ensure package metadata is up to date:
  * [X] `Copyright` and license notices.
  * [X] Announcements of user-visible changes since last release in [`NEWS.md`](https://github.com/magnars/dash.el/blob/master/NEWS.md).
* [X] Bump `Version` library header and regenerate docs.
* [X] Create [annotated and signed Git tag](https://github.com/magnars/dash.el/issues/152) with bumped version.
* [X] Update GitHub metadata accordingly:
  * [X] [Create release](https://github.com/magnars/dash.el/releases) based on bumped tag with relevant announcements from `NEWS.md`.

    For what to include see e.g.:
    - [`(info "(maintain) Announcements")`](https://www.gnu.org/prep/maintain/html_node/Announcements.html)
    - https://lists.gnu.org/r/tramp-devel/2021-06/msg00005.html
  * [X] Close bumped [project](https://github.com/magnars/dash.el/projects) and [milestone](https://github.com/magnars/dash.el/milestones).
* [X] Verify that installing latest release works:
  * [X] [GNU ELPA](https://elpa.gnu.org/packages/dash.html).
  * [X] [GNU-devel ELPA](https://elpa.gnu.org/devel/dash.html).
  * [X] [MELPA Stable](https://stable.melpa.org/#/dash).
  * [X] [MELPA](https://melpa.org/#/dash).