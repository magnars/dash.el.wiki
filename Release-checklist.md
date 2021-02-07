* [ ] Triage open issues and pull requests for inclusion in release.
* [ ] Ensure package metadata is up to date:
  * [ ] `Copyright` and license notices.
  * [ ] Announcements of user-visible changes since last release in `NEWS.md`.
* [ ] Bump `Version` library header.
* [ ] Create annotated and signed Git tag with bumped version.
* [ ] Update GitHub metadata accordingly:
  * [ ] Create release based on bumped tag with relevant announcements from `NEWS.md`.
  * [ ] Close bumped project and milestone.
* [ ] Verify that installing latest release from GNU ELPA, MELPA Stable, and MELPA works.