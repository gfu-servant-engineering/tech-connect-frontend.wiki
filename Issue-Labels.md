# Issue Labels
For each issue created, labels should be added an maintained so people can stay up-to-date with progress and issue information. Correctly labeled issues make organization, and filtering much easier to manage. This page will outline the schema, and use of each label for general ease of use and organization.

## Table of Contents
- [Label Categories](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#label-categories)
- [Specific Label Definitions](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#specific-label-definitions)
  - [Priority Labels](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#priority-labels)
  - [Status Labels](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#status-labels)
  - [Type 1 Labels](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#type-1-labels)
  - [Type 2 Labels](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Issue-Labels#type-2-labels)

## Label Categories
There are three main types of labels; each one _should occur once_, and only once:
- Priority
  - Tells the importance of each issue.
- Status
  - Shows the state of the issue.
- Type 1
  - Should be shortened just to 'Type'. Tells what the issue itself is about.

There is one optional label:
- Type 2
  - Better thought as 'Location'
  - Better narrows down the issue type

## Specific Label Definitions
A better breakdown on when each label should be added.

### Priority Labels
- ![Priority: Low]
  - Issue dealing more with polish rather than functionality
- ![Priority: Medium]
  - Average priority
  - Default, go-to priority with a significant impact on functionality
- ![Priority: High]
  - Significant, possibly build breaking issue
- ![Priority: Critical]
  - Typically used for an important hot-fix issue
  - Main functionality depends on this issue being solved

### Status Labels
- ![Status: Pending]
  - New issues, un-reviewed by someone on the developer team for a proper status label.
- ![Status: Available]
  - Approved as a valid issue but has not yet been assigned.
- ![Status: Accepted]
  - Issue is assigned to a developer but is not currently being worked on.
- ![Status: In Progress]
  - Issue is actively being worked on.
- ![Status: Completed]
  - Issue has been solved and committed.
  - This issue will be closed if live on the master branch, else it will be open with this label.
    - Do not close in issue if it has not been merged with master, simply change the status label to this.

### Type 1 Labels
- ![Type 1: Bug]
  - Self-explanatory, thar be a bug.
- ![Type 1: Maintenance]
  - Maintenance issues don't typically have a direct visual impact on the live version of the project.
  - These refer to anything related to organization or code refactoring.
- ![Type 1: Question]
  - Anything that does not affect the code is probably a question.
  - This could be anything from how a certain API like Strapi works, to where do babies come from. We'd prefer it to be project related 😉 .
- ![Type 1: Enhancement]
  - If the issue does not fall into any other Type 1 category, it falls into an Enhancement.
  - Enhancements are general changes to the visual aspect of the project. They can be adding or removing features, or changes to existing features.

### Type 2 Labels
These do not need to be listed individually, because the use is quite literally on the title itself. These are 'location' labels, and should be used to narrow down the issue to a specific area of work. These are optional, but encouraged to use for organization with filters.

[Priority: Critical]: https://user-images.githubusercontent.com/23219465/66690609-fba05c80-ec45-11e9-8a87-5aea6363e135.png "Priority: Critical"
[Priority: Low]: https://user-images.githubusercontent.com/23219465/66690670-72d5f080-ec46-11e9-9c97-4196601d2188.png "Priority: Low"
[Priority: Medium]: https://user-images.githubusercontent.com/23219465/66690765-14f5d880-ec47-11e9-85c1-ce83f91cd22d.png "Priority: Medium"
[Priority: High]: https://user-images.githubusercontent.com/23219465/66690805-58504700-ec47-11e9-934b-81a09bb6a769.png "Priority: High"
[Status: Pending]: https://user-images.githubusercontent.com/23219465/66690991-70749600-ec48-11e9-8bab-523310a4ab6a.png "Status: Pending"
[Status: Available]: https://user-images.githubusercontent.com/23219465/66691120-f7297300-ec48-11e9-9a1d-45bc8eafd792.png "Status: Available"
[Status: Accepted]: https://user-images.githubusercontent.com/23219465/66691195-6606cc00-ec49-11e9-9df9-7aaf4f5b1174.png "Status: Accepted"
[Status: In Progress]: https://user-images.githubusercontent.com/23219465/66691243-b847ed00-ec49-11e9-9e0b-e7b965d86537.png "Status: In Progress"
[Status: Completed]: https://user-images.githubusercontent.com/23219465/66691262-e62d3180-ec49-11e9-8fef-234d7f009a57.png "Status: Completed"
[Type 1: Bug]: https://user-images.githubusercontent.com/23219465/66691339-79fefd80-ec4a-11e9-9ee4-72a69046a4d3.png "Type 1: Bug"
[Type 1: Enhancement]: https://user-images.githubusercontent.com/23219465/66691364-adda2300-ec4a-11e9-9efc-81c02ad90130.png "Type 1: Enhancement"
[Type 1: Maintenance]: https://user-images.githubusercontent.com/23219465/66691449-4cff1a80-ec4b-11e9-895a-71533f70d7fd.png "Type 1: Maintenance"
[Type 1: Question]: https://user-images.githubusercontent.com/23219465/66691526-eaf2e500-ec4b-11e9-9653-281caff97b2f.png "Type 1: Question"