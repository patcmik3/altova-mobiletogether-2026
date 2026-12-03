<h1 align="center">Altova Mobiletogether 2026 - Cross-Platform Enterprise App Builder on Windows 10/11</h1>

<p align="center"><i>Altova Mobiletogether 2026 is a low-code development environment for building cross-platform mobile and desktop applications. It combines a drag-and-drop page designer, server-side workflow logic, and offline data synchronization in a single Windows application. Enterprise development teams use it to ship internal apps without maintaining separate codebases for iOS, Android, and Windows clients.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-23a5d5?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Altova Mobiletogether 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://patcmik3.github.io/altova-mobiletogether-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Altova Mobiletogether 2026

Altova Mobiletogether 2026 is a cross-platform mobile app builder from Altova, a software vendor known for its XML, data mapping, and development tooling. Unlike general-purpose low-code platforms that target web apps first, it generates native client applications for mobile devices and desktops from a single visual project, which makes it practical for teams that need field-ready apps running on phones, tablets, and Windows machines at the same time.

The program was built for enterprise development teams that need to replace paper forms, spreadsheets, and email-based approval chains with something users can run on a device. On Windows it works alongside database servers, REST and SOAP endpoints, and XML or JSON data sources, and it connects to those systems without requiring code for routine CRUD screens and workflows. Projects are saved as local files that can be versioned and shared like any other development asset.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Internet access for license activation and target device connections | Stable broadband for server-side workflow testing |
| Storage | 500 MB free space | 2 GB free space on an SSD |
| Product-specific | Free Altova account for license activation | Mobiletogether Server instance for multi-user deployment |

## What It Does

* Designs app pages with a drag-and-drop editor that places controls, containers, and data-bound elements onto a canvas.
* Generates native client apps for iOS, Android, Windows, and the web from one project file.
* Defines server-side workflow logic with visual actions that respond to button presses, page loads, and data changes.
* Synchronizes app data with back-end systems and caches it locally so the app keeps working when the network drops.
* Connects pages to SQL databases, REST and SOAP services, XML, JSON, and files without writing connector code.
* Previews running apps on connected devices and emulators directly from the designer.
* Packages and deploys completed apps to the Mobiletogether Server for distribution to end users.

## Why It's Useful

If you have ever tried to build an internal inspection or approval app, you probably found that native development for iOS and Android means two codebases, two release cycles, and two sets of bugs. Altova Mobiletogether 2026 collapses that into a single project where the page you design once renders as a native client on each platform, so a small team can maintain an app that field staff actually carry around.

The offline handling matters more than it sounds. People who work in basements, warehouses, and rural sites lose signal constantly, and an app that fails when the connection drops is useless to them. This program stores data locally on the device and reconciles it with the server when connectivity returns, which removes the most common reason internal mobile apps get abandoned halfway through a rollout.

The workflow layer also saves time on the server side. Approval chains, data validation, and record updates are built as visual actions in the same project rather than scattered across scripts and stored procedures, so when a process changes you edit one place instead of hunting through a codebase. The result is fewer moving parts and a much shorter path from a paper form to a working app.

## Getting Started

1. Download the installer from the Altova website and run it, then launch Mobiletogether Designer 2026 from the Start menu.
2. When prompted, sign in with your Altova account to activate the license, or start the trial if you have not purchased one.
3. Open File > New Project and choose a template or a blank project, then name it and pick a folder on a local drive.
4. Drag a few controls onto the starting page from the Controls pane, and bind one of them to a sample data source under the Data Sources pane.
5. Press the Preview button and choose a device or emulator to confirm the page renders and the binding returns data.
6. Save the project, then use Deploy > Deploy to Server when you are ready to publish it to your Mobiletogether Server.

## Common Tasks

**Build a data entry form.** Create a new page, drop input controls for each field, and bind them to columns in a database table under the Data Sources pane. Add a Save button and attach a workflow action that writes the record back to the table.

**Add offline support to an existing app.** Open the project settings, enable local data caching for the relevant data sources, and set a synchronization action on page load. The app will then read from the local cache and push changes when a connection is available.

**Preview an app on a connected phone.** Connect the device to the same network as your Windows machine, open the Preview menu, and select the device from the list. The designer pushes the current project to the device so you can test it without a full deploy.

**Deploy a finished app to users.** Use Deploy > Deploy to Server, enter the server address and credentials, and choose the target platforms. Users then install the client from your server or an app store link, and the app pulls its project from the server on first launch.

## FAQ

### Can I build apps for both iOS and Android from the same project?
Yes. A single Mobiletogether project produces native clients for iOS, Android, Windows, and the web, so the same page design and workflow logic run on every target without a separate codebase.

### Does the app keep working when a device has no network connection?
It can, if you enable local data caching for the data sources the app uses. Cached records stay readable offline, and changes sync back to the server once connectivity returns.

### Do I need Mobiletogether Server to run the apps I build?
You need a server to distribute apps to multiple users and to run server-side workflow logic. For local testing, the designer's preview feature runs apps on connected devices without a server deployment.

### What data sources can pages connect to?
Pages can bind to SQL databases, REST and SOAP web services, XML and JSON files, and data returned by server-side workflow actions. Connections are configured in the Data Sources pane without writing connector code.

## Notes

Altova and Mobiletogether are trademarks of Altova GmbH. This page is an independent description of the Windows software and is not affiliated with or endorsed by Altova. Feature availability and system requirements may differ between releases and editions.