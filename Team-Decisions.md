description

## Table of contents
 - [Agile strategies](#agile-strategies)
 - [Development strategies](#development-strategies)


## Agile strategies
We decided in the team to roughly follow the [**extreme programming**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#extreme-programming) workflow.

@0815Sailsman (and in part @flamion) will mostly take over the role of [**PM**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#project-manager) and be responsible for populating the backlog with new issues. Once the team decides, that the todo column of our kanban board is too empty, we will have an [**IPM**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#integration-planning-meeting) and as a team decide which stories from the backlog will be moved to the todo column. In the scope of this meeting, we will also discuss all of these moved tickets and answer any emerging questions regarding them. This ensures, that we always have enough work available as a team.

## Development strategies
### Testing
We as a team decided to put a lot of focus on testing our application. Especially the Bytecode VM should be tested extensively. If it fits your situation, try to apply [**TDD**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#test-driven-development).
In general, try to unit test more complex logic sections, by themselves, integration test stuff like endpoints, and e2e test larger workflows (e.g. an entire game walkthrough).

### Git workflow
When it comes to our git workflow, we try to be relatively flexible. Your as a developer are responsible for deciding, if your current ticket / story / preference requires you to work on a branch inspired by [**gitflow**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#test-driven-development) or not. 
If you feel confident enough to adopt [**trunk based development**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#trunk-based-development) feel free to do that aswell.

### Architecture
We want to work with a [**hexagonal / clean architecture**](https://github.com/corewar-teamprojekt/corewar/wiki/Glossary-and-References#hexagonal--clean-architecture) in the backend.

### Documentation
Every developer is responsible by themselves for writing javadoc / doc comments in general for their methods and docs in general. Please be thorough with writing docs!
