# Blazor DataGrid — Hide Default Grid Spinner and Show Customized Spinner

A sample Blazor application demonstrating how to hide the default loading spinner of the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component and show a customized spinner using the [Blazor Spinner](https://www.syncfusion.com/blazor-components/blazor-spinner) component in a Blazor server-side application.

## Overview

The default spinner rendered by the DataGrid is hidden with CSS, and a separate `SfSpinner` component is displayed in its place. The custom spinner is shown on the initial grid load and when sorting starts, and it is hidden once the data is bound to the grid.

## Features

- **Default Spinner Hidden** — The built-in `.e-spinner-pane` of the DataGrid is hidden with CSS.
- **Custom Spinner** — An `SfSpinner` with the `e-spin-overlay` CSS class replaces the default loading indicator.
- **Grid Event Integration** — The spinner is shown in the `OnLoad` and `OnActionBegin` (sorting) events and hidden in the `DataBound` event.
- **Paging and Sorting** — A DataGrid with 75 sample orders, with paging and sorting enabled.
- **Blazor Server Architecture** — Interactive server rendering with the Fluent 2 theme.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`HideGridSpinner.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `HideGridSpinner.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts, and go to the **DataGrid** page.

## References

**Documentation**:

* https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app
* https://blazor.syncfusion.com/documentation/spinner/getting-started-with-server-app

**Live example**:

* https://blazor.syncfusion.com/demos/datagrid/overview?theme=fluent2
