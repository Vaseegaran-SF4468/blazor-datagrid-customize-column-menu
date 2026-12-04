# Blazor DataGrid — Customize Column Menu

A sample Blazor application demonstrating how to customize the column menu of the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component in a Blazor server-side application.

## Overview

This sample adds a custom item, **Change Freeze Direction**, to the DataGrid column menu. Clicking it toggles the frozen **Order ID** column between left and right. The column menu is disabled for the **Customer Name** column.

## Features

- **Custom Column Menu Item** — Add an item to the column menu using `ColumnMenuItems`.
- **Column Menu Click Handling** — Handle the `ColumnMenuItemClicked` event to run custom logic.
- **Dynamic Freeze Direction** — Switch the frozen Order ID column between left and right at runtime.
- **Per-Column Control** — Hide the column menu for specific columns with `ShowColumnMenu="false"`.
- **Paging** — Browse the 75 sample orders with paging enabled.
- **Blazor Server Architecture** — Interactive server rendering with the Fluent 2 theme.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizeColumnMenu.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizeColumnMenu.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts, then select **DataGrid** to open the sample.

## References

**Documentation**:

* https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app
* https://help.syncfusion.com/grid-sdk/blazor/data-grid/column-menu
