Purpose
-------

This is a dumping ground for questions and discussion points related to requirements or architecture.

Detail
------

* Workflow: how are local roles managed in relation to assigned parties (clearly, the assigned parties must act, which implies they must at least be able to view and mark task status)?
* Permissions: what additional permissions are needed to allow for needed workflow.
* Template/boilerplate for email notification?
* Discussion: determine general strategy for storing per-party reminder preference overrides for a specific task or task container.
* Discussion: when a task's assignment and reminder defaults are managed by its containing folder, how to ensure that personal preferences are edited there and not individual tasks?  E.g. 9 monthly forms are in a series (folderish), the default reminder is: forms are due 7 days after end-date, 
* Discussion/planning: Determine if "last-Friday of the week after end" style rules should be in scope for due-date, when computed from start or end?  May be able to re-use [this](https://github.com/upiq/uu.formlibrary/blob/master/uu/formlibrary/utils.py#L288)
* Identify use-cases for behaviors and extension by other add-on types
* Identify architectural approach to supporting various workspace implementations, including but not limited to collective.teamwork and collective.workspace (e.g. use adapters for principal lookup in local context?).
* Identify components to be used for query of assigned users
* Identify lookup metaphors (search/browse/autocomplete/etc)
  * Determine widget most appropriate
  * Determine supporting components (vocabularies, adapters) needed
  * Determine any additional UI work (e.g. JavaScript/CSS, or form widget) needed

