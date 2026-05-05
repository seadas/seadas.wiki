### From the _theoretical_ point of view:

* **tags** are symbolic names for a given _revision_. They always point to the same object (usually: to the same revision); they do not change.
* **branches** are symbolic names for _line of development_. New commits are created on top of branch. The branch pointer naturally advances, pointing to newer and newer commits.


### From the _technical_ point of view:

* **tags** reside in `refs/tags/` namespace, and can point to _tag objects_ (annotated and optionally GPG signed tags) or directly to commit object (less used lightweight tag for local names), or in very rare cases even to _tree object_ or _blob object_ (e.g. GPG signature).
* **branches** reside in `refs/heads/ `namespace, and can point only to _commit objects_. The HEAD pointer must refer to a branch (symbolic reference) or directly to a commit (detached HEAD or unnamed branch).
* **remote-tracking branches** reside in `refs/remotes/<remote>/` namespace, and follow ordinary branches in remote repository ` <remote>`.