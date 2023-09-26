## Github Actions

### Github Issues <--> Pivotal Tracker sync

Github Issues is a "catch all" for bugs, questions, and feature requests from users. [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2477110) is for what Freenet's paid developers are working on - so it includes time tracking, forecasting, etc.

Adding a "planned" label to a Github Issue will trigger a [Github Action](https://github.com/freenet/freenet-core/blob/main/.github/workflows/pt_sync.yml) that will copy the issue to Pivotal Tracker as a story, however stories can also be created in PT directly without a corresponding Github Action.