# Roadmap 3.0

## Release steps

Make individual release steps be own classes - but still being tasks - and allow different release flows. Also enable different steps for certain cvs (like push for git).
With this change there is no need for different scm adapters, but rather different flows for every scm need to exist who decide what steps to run.

Every release step can have configuration. Every flow be customizable in some way by hooking into the flow and call custom tasks.

## Multi project release

Support all configurations of multigradle projects out of the box.

combinations include
* project and subprojects contain code and share the same version
* project and subprojects contain code and don't share the same version
* only subprojects contain code and share the same version
* only subprojects contain code and don't share the same version

Allow releasing everything at once or every (sub)project individualy.

## Smaller features
* Allow dry run, by renaming all tasks so that dependent tasks would not be triggered.