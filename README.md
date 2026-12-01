# Task Scheduling and Markers in Blazor Gantt Chart

The [Blazor Gantt Chart](https://www.syncfusion.com/gantt-sdk/blazor-gantt-chart) is a project planning and management tool that provides a Microsoft Project-like interface to display and manage hierarchical tasks with timeline details. 

This repository contains a sample Blazor Web Application that demonstrates task scheduling behaviors and marker features available in the Syncfusion Blazor Gantt Chart. The sample focuses on different scheduling modes and visual indicators used in project planning and tracking scenarios.

## Project overview

The Blazor Gantt Chart provides flexible task scheduling capabilities along with multiple marker options to highlight important dates and events on the project timeline. This project showcases how tasks can be scheduled automatically, manually, or through custom scheduling logic, as well as how unscheduled tasks and baselines are represented within the Gantt Chart timeline.

In addition to scheduling features, the sample demonstrates the use of markers to visually emphasize significant points in the schedule. Event markers, data markers, and holidays are displayed on the timeline to improve schedule visibility and planning accuracy.

## Features

### Task scheduling
- Automatic scheduling
- Manual scheduling
- Custom scheduling logic
- Unscheduled tasks
- Baseline visualization for schedule comparison

### Markers
- Event markers for key milestones
- Data markers for specific task-related dates
- Holiday markers for non-working days

## Prerequisites

- Visual Studio 2022 (or later) or Visual Studio Code
- .NET SDK 8.0 or later
- Syncfusion Blazor Gantt NuGet package
- A valid Syncfusion license (Community or Trial)

## How to run the project

**Visual Studio 2022**

1. Clone or checkout this repository to a local folder.
2. Open the project file (`.csproj`) in Visual Studio 2022 or later.
3. Restore the required NuGet packages.
4. Run the application.
5. Navigate to the page hosting the Gantt Chart.
5. Explore different task scheduling modes and review the displayed markers on the timeline.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the directory containing `.csproj` file.
4. Restore the NuGet packages by running the following command:
   ```bash
   dotnet restore
   ```
5. Build the application by running the following command:
   ```bash
   dotnet build
   ```
6. Run the application by executing the following command:
   ```bash
   dotnet run
   ```

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: https://help.syncfusion.com/gantt-sdk/blazor/gantt-chart/scheduling-tasks

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
