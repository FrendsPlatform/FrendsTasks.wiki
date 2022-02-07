# Technical Project Setup

- Target .NET Standard 2.0 and .NET Core 6.0 in both task project and testing project
- Task project namespace should be Frends.SYSTEM.ACTION, task class name should be SYSTEM and task method name should be ACTION
  - Example: namespace = Frends.Salesforce.Query, class name = Salesforce (in namespace Frends.Salesforce.Query) and method name = Query.

## Repository Structure

GitHub Actions in .git/workflows, because this is the only place they can be in

Each task should have its own subfolder. The subfolder should contain task-specific solution, that in general contains the task project and test project.

- .git/workflows
  - ACTION1_test.yml
  - ACTION1_main.yml
  - ACTION1_release.yml
  - ACTION2_test.yml
  - ACTION2_main.yml
  - ACTION2_release.yml
- Frends.SYSTEM.ACTION1
  - Frends.SYSTEM.ACTION1.sln
  - Frends.SYSTEM.ACTION1
    - Frends.SYSTEM.ACTION1.csproj
  - Frends.SYSTEM.ACTION1.Tests
    - Frends.SYSTEM.ACTION1.Tests.csproj
- Frends.SYSTEM.ACTION2
  - Frends.SYSTEM.ACTION2.sln
  - Frends.SYSTEM.ACTION2
    - Frends.SYSTEM.ACTION2.csproj
  - Frends.SYSTEM.ACTION2.Tests
    - Frends.SYSTEM.ACTION2.Tests.csproj