# How to update the contrib index (catalog website)

## Prerequisites:
  * You have a clone of the catalog repo (HEAD is on the tip of `master`).
  * You are already a member of the team _contrib-author_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).

## Follow the steps:
  * `git clone https://github.com/qooxdoo-contrib/platform.git platform.git`
  * `cd platform.git/catalog-webinterface/infrastructure/`
  * `./create-contrib-index.py`
  * `cd ../../../catalog.git`
  * `git checkout gh-pages`
  * `cp ../platform.git/catalog-webinterface/website/json/contribindex.json json/`
  * `git add json/contribindex.json`
  * `git commit ...`
  * `git push origin gh-pages`
  * Check if catalog website still works and contains your updates.
