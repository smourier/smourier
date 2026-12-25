## Some of the projects you can find here:

#### .NET native AOT publishing projects

* [AOTrino](https://github.com/aelyo-softworks/AOTrino) - Electron-like desktop apps on .NET AOT + WebView2, single-exe, Windows x64, front-end-framework-agnostic (React/Fluent UI layers optional).
* [Treemapolis](https://github.com/smourier/Treemapolis) - Turns the Windows shell namespace into a 3D treemap: every folder is a slab, every file a building as big as it weighs on disk. It is a technology demo of DirectX 12 driven from C# and .NET NativeAOT, and it is also a genuinely fast disk space explorer.
* [Filociraptor](https://github.com/smourier/Filociraptor) - A fast Windows file manager written in C#, rendered with Direct2D and compiled with AOT. GPU drawn, fully virtualized and allocation free on the hot path, so folders with thousands of files open and scroll instantly.
* [tabsh](https://github.com/smourier/tabsh) - A Windows command shell where TAB navigates the file system and Windows shell namespace instead of merely listing it. Runs under Windows Terminal exactly like any other shell. Supports Windows 7, x86, x64 and ARM64.
* [DirectN AOT](https://github.com/smourier/DirectNAOT) - A DirectN (see below) AOT compatible version. Only for .NET Core 9 and beyond.
* [ShellBat and ShellN](https://github.com/smourier/ShellBat) - A modern Windows file explorer with file viewers, multi-instance workflows, terminal integration, search capabilities, and deep Windows Shell interoperability. Solution also contains ShellN, .NET interop classes for Windows Shell APIS with full AOT publishing support
* [Wice](https://github.com/aelyo-softworks/Wice) - The "Windows Interface Composition Engine" is a .NET C# UI engine for creating Windows application, for .NET Framework and .NET Core, compatible with AOT publishing.
* [Wic .NET](https://github.com/smourier/WicNet) - .NET interop classes for WIC (Windows Imaging Component), Direct2D and DirectWrite. With .NET 10+ AOT publishing support.
* [WebView2 AOT](https://github.com/smourier/WebView2Aot) - WebView2 .NET AOT publishing compatible bindings independent from WinForms or WPF.
* [ActiveN](https://github.com/smourier/ActiveN) - A lightweight framework for building classic COM components and OLE/ActiveX controls in modern fully AOT-compatible .NET, with registration-ready deployment.
* [AOT Net Com Host](https://github.com/smourier/AotNetComHost) - A development-time "thunk" dll tool that enable COM support (registration, etc.) for not-yet published .NET AOT COM objects for easier debugging.
* [SQLNado AOT](https://github.com/smourier/SQLNadoAot) - SQLNado (SQLite Not ADO) is a lightweight, bloat-free object-persistence framework for SQLite, the fully NativeAOT and trim-clean evolution of [SQLNado](https://github.com/smourier/SQLNado), rebuilt on .NET 10 with a Roslyn source generator instead of runtime reflection.
* [JS Runtime AOT](https://github.com/smourier/JsRuntimeAot) - A .NET9+ AOT compatible wrapper over the Microsoft "Chakra" JavaScript engine (aka JScript9.dll). => It's just one 2500 lines of C# file that allows you to run Javascript code from .NET.
* [Windows Task Scheduler AOT](https://github.com/smourier/WindowsTaskSchedulerAot) - A .NET9+ AOT compatible wrapper over the Windows Task Scheduler API.
* [Material Skin](https://github.com/smourier/MaterialSkin) - Theming .NET WinForms 10+ to Google's Material Design principles v2, AOT publishing compatible.

#### Windows 11 Virtual Camera
* [VCam Sample](https://github.com/smourier/VCamSample) - A Windows 11 Virtual Camera sample code in C++.
* [VCam .NET Sample](https://github.com/smourier/VCamNetSample) - A Windows 11 Virtual Camera sample code. It's the C# version of VCamSample that uses DirectN for .NET Framework and DirectNAot for .NET Core.

#### Tools
* [Doxie](https://github.com/smourier/Doxie) - A search engine, local to your machine, focused on source (or textual information) code (based on SQLNado and Lucene .NET).
* [App Settings Studio](https://github.com/smourier/AppSettingsStudio) - A GUI for centralizing .NET appsettings.json management. Provides a unified view to edit, validate, and apply changes across multiple projects and/or binaries, including WSL on Windows, with support for live updates.
* [Jump List Explorer](https://github.com/smourier/JumpListExplorer) - A (forensics) tool to view and remove Windows JumpLists.
* [Device Explorer](https://github.com/smourier/DeviceExplorer) - A tool that displays the hardware attached to a Windows computer, similar to Device Manager. It also shows Association EndPoints dynamically (Bluetooth endpoints, UPnP, etc.) and Bluetooth LE advertisements.
* [Trace Spy](https://github.com/smourier/TraceSpy) - TraceSpy is a pure .NET, 100% free and open source, alternative to the very popular SysInternals DebugView tool.
* [Traces To CSV](https://github.com/smourier/TracesToCsv) - An ASP.NET Core app that continuously digest traces sent from HTTP(S) clients and creates csv files from them.
* [Raw Input Reader](https://github.com/smourier/RawInputReader) - A tool to read raw input from mouse, keyboard, or other hid devices.
* [ASCII Folder](https://github.com/smourier/AsciiFolder) - A console tool that generates an ASCII (well, UNICODE in fact) tree from a local folder.
* [CSharp Merge](https://github.com/smourier/CSharpMerge) - A console utility to merge .cs source files from a directory into one unique .cs file. Uses Roslyn.
* [Melusyn](https://github.com/smourier/Melusyn) - A command-line tool that generates Mermaid diagrams (as Markdown) from Visual Studio solutions and MSBuild C# projects.
* [Time Zone Changer](https://github.com/smourier/TimeZoneChanger) - A .NET apphost that runs in a custom time zone. Useful for testing apps in different time zones w/o rebooting nor changing Windows time zone.
* [Time Traveler](https://github.com/smourier/TimeTraveler) - A tool that runs any .NET executable in a parallel world, where time is not the same.
* [Auto Close Folder](https://github.com/smourier/AutoCloseFolder) - A Visual Studio extension that automatically closes folders when the last document from it is closed.
* [Binding Redirect Generator](https://github.com/smourier/BindingRedirectGenerator) - A tool to generate binding redirects from assemblies in a given path (for .NET Framework).
* [Normalize Line Endings](https://github.com/smourier/NormalizeLineEndings) - A tool to normalize files line ending.
* [VIM 2 VHD](https://github.com/smourier/VIM2VHD) - Pure C# version of VIM2VHD.
* [PDF Text Mask](https://github.com/smourier/PdfTextMask) - A C# tool to mask (and destroy from original text) portions of text in a document.
* [D3D12 SDK Version Patcher](https://github.com/smourier/D3D12SDKVersionPatcher) - A tool that can patch a .exe file exports to enabled DirectX 12 Agility SDK versioning

#### .NET Library and Components (Property Grid, etc.)
* [DirectN](https://github.com/smourier/DirectN) - Direct interop Code for .NET Framework, .NET Core and .NET 5+ : DXGI, WIC, DirectX 9 to 12, Direct2D, Direct Write, Direct Composition, Media Foundation, WASAPI, CodecAPI, GDI, Spatial Audio, DVD, Windows Media Player, UWP DXInterop, WinUI3, etc. This project is legacy, it should only be used if .NET Framework is a target.
* [SQLNado](https://github.com/smourier/SQLNado) - SQLNado (SQLite Not ADO) is a .NET lightweight bloat-free wrapper and object persistence framework based on SQLite.
* [HTMLNado](https://github.com/smourier/HtmlNado) - An .NET HTML parser and writer. Provided as single .cs file HtmlNado.cs for easier integration with any .NET C# project.
* [WinUI3 PropertyGrid](https://github.com/smourier/WinPropertyGrid) - A WinUI3 property grid component.
* [Wpf PropertyGrid](https://github.com/smourier/WpfPropertyGrid) - A .NET Core 9+ WPF property grid that supports the newer ThemeMode XAML attribute.
* [Zero-Dep JSON](https://github.com/smourier/ZeroDepJson) - A versatile .NET Json parser in only one .cs file, with zero dependencies, supporting .NET Framework's 4.8 as well as .NET Core.
* [ProxyServer](https://github.com/smourier/ProxyServer) - A simple proxy server written in C#.
* [Sheet Reader](https://github.com/smourier/SheetReader) - A simple CSV, XLSX or JSON data sheet reader, and a WPF Sheet Control to display the tabular data.
* [Futese](https://github.com/smourier/Futese) - A simple in-memory persistable full text search engine in less than 1000 lines of C# code.

#### Sample code projects demonstrating something (WinUI3, COM, etc.)
* [Winforms Sandbox](https://github.com/smourier/WinformsSandbox) - A sample Windows Forms .NET app that hosts the real and only Windows Sandbox.
* [WinUI3 Windows](https://github.com/smourier/WinUI3Windows) - A WinUI3 application that opens another Xaml window running on another thread.
* [WinUI3 Ink](https://github.com/smourier/WinUI3Ink) - A sample implementation of an InkCanvas custom control in C# for WinUI3.
* [Win32 Shows WinUI3](https://github.com/smourier/Win32ShowsWinUI3) - A simple Win32 desktop classic application (in C++) that can show WinUI3 elements (in .NET C#).
* [WinUI3 Notify Icon](https://github.com/smourier/WinUI3NotifyIcon) - A WinUI3 application that has a notify icon in the system tray. Once the icon in the notification has been clicked, a full WinUI3's Window is displayed.
* [XPS & PDF Print Samples](https://github.com/smourier/XpsPrintSamples) - XPS and PDF file printing samples.
* [Example Widget Provider](https://github.com/smourier/ExampleWidgetProviderAot) - ExampleWidgetProvider project in .NET 10 AOT
* [Excel Out-Of-Process RDT Server](https://github.com/smourier/ExcelOutOfProcessRdtServer) - An Excel out-of-process Real-Time Data (RTD) server written in .NET Core.
* [Reg-free .NET COM](https://github.com/smourier/RefreeNetCom) - A .NET 10+ registry-free In-Process COM server.
* [Reg-free .NET COM Server](https://github.com/smourier/RegfreeNetComServer) - A .NET 10+ registry-free Out-Of-Process COM server that also demonstrates 32-64 bit communication.
* [Out-Of-Process COM Server](https://github.com/smourier/OutOfProcessCOMServer) - An ATL C++ Out-Of-Process COM server and clients (C++, .NET, VBscript) sample.
* [MF Decode H264](https://github.com/smourier/MFDecodeH264) - A C++ console application code that decodes an H264 raw file using Media Foundation's H.264 Video Decoder.

## Products

Windows apps published by **[Aelyo Softworks](https://www.aelyo.com)**, all NativeAOT, and built on the libraries above.

| | | |
|---|---|---|
| **[Fast Markdown Viewer](https://www.aelyo.com/FastMarkdownViewer/FastMarkdownViewer.html)** | Super fast markdown viewer, files as real pages, with tables, diagrams, math and colored code in place, in fourteen page styles.  | [Store](https://apps.microsoft.com/detail/9NK785X772ZL?cid=smo-github) |
| **[Markup Pad](https://www.aelyo.com/MarkupPad/MarkupPad.html)** | Monaco-based editor for XML, JSON and Markdown, with Mermaid preview — **100% free** | [Store](https://apps.microsoft.com/detail/9PLB453K4P6Q?cid=smo-github) |
| **[Code Contour](https://www.aelyo.com/CodeContour/CodeContour.html)** | Code Contour measures the shape of your source code, reads every file, 81 languages, reporting lines, comments, methods, complexity and maintainability, chart, churn, exports — **freemium** | [Store](https://apps.microsoft.com/detail/9P7P9G1F26JV?cid=smo-github) |
| **[FindString Explorer](https://www.aelyo.com/FindStringExplorer/FindStringExplorer.html)** | Pulls the readable strings from any file, text or binary. Source code, logs, binaries all searched the same way, and so is everything inside archives (zip, 7z, RAR, etc).  | [Store](https://apps.microsoft.com/detail/9NSVZFLJ8ZZF?cid=smo-github) |
| **[Automatic Pixel Ruler](https://www.aelyo.com/PixRuler/AutomaticPixelRuler.html)** | Measures rectangles on screen, detecting their edges automatically | [Store](https://apps.microsoft.com/detail/9NR8MSHJR7RC?cid=smo-github) |
| **[GPS Explorer Preview](https://www.aelyo.com/GPSExplorer/GPSExplorerPreview.html)** | Adds GPX, FIT, TCX, KML, KMZ, IGC and GeoJSON files to Windows Explorer  | [Store](https://apps.microsoft.com/detail/9NNHCH8XTD04?cid=smo-github) |
| **[STEP Explorer Preview](https://www.aelyo.com/STEPExplorer/STEPExplorerPreview.html)** | Adds STEP Explorer adds native STEP and IGES support to Windows Explorer  | [Store](https://apps.microsoft.com/detail/9NPK0HLHFZ09?cid=smo-github) |
| **[PSD Explorer Preview](https://www.aelyo.com/PSDExplorer/PSDExplorerPreview.html)** | Adds PSD Explorer adds native PSD, PSB, Clip Studio Paint, Affinity, Krita, and OpenRaster files support to Windows Explorer  | [Store](https://apps.microsoft.com/detail/9P953BZDL1SV?cid=smo-github) |
| **[3D Explorer Preview](https://www.aelyo.com/3DExplorer/3DExplorerPreview.html)** | Adds 3D Explorer adds native STL, OBJ, PLY, 3MF, glTF, FBX and G-code support to Windows Explorer  | [Store](https://apps.microsoft.com/detail/9NZHBD6KG2C1?cid=smo-github) |
| **[PCB Explorer Preview](https://www.aelyo.com/PCBExplorer/PCBExplorerPreview.html)** | Adds Gerber, Excellon and PCB fabrication files, in 2D and 3D to Windows Explorer| [Store](https://apps.microsoft.com/detail/9PHBBFGJX3Q0?cid=smo-github) |
| **[CAD Explorer Preview](https://www.aelyo.com/CADExplorer/CADExplorerPreview.html)** | Adds DWG and DXF drawings to Windows Explorer | [Store](https://apps.microsoft.com/detail/9P53RGN3WJH9?cid=smo-github) |
| **[JPEG 2000 Explorer Preview](https://www.aelyo.com/JPEG2000Explorer/JPEG2000ExplorerPreview.html)** | Adds JP2, J2K and HTJ2K, including very large images, to Windows Explorer | [Store](https://apps.microsoft.com/detail/9PBFB3XF6PJG?cid=smo-github) |
| **[JXL  Explorer Preview](https://www.aelyo.com/JXLExplorer/JXLExplorerPreview.html)** | Brings JPEG XL to Windows: thumbnails, a live preview,  an app to open, zoom and play your images, save them as JPEG XL or JPEG | [Store](https://apps.microsoft.com/detail/9NQ00M1GKDPJ?cid=smo-github) |
| **[SVG Explorer Preview](https://www.aelyo.com/SVGExplorer/SVGExplorerPreview.html)** | Adds SVG, with conversion to raster formats to Windows Explorer | [Store](https://apps.microsoft.com/detail/9MZD357J4FR6?cid=smo-github) |
| **[FITS Explorer Preview](https://aelyo.azurewebsites.net/FITSExplorer/FITSExplorerPreview.html)** | Adds FITS, XISF and SER formats to Windows Explorer | [Store](https://apps.microsoft.com/detail/9N4MRCXNWZN7?cid=smo-github) |
| **[Embroidery Explorer Preview](https://www.aelyo.com/EmbroideryExplorer/EmbroideryExplorerPreview.html)** | Adds PES, DST, JEF, EXP, VP3, HUS, VIP, XXX and more than thirty other machine embroidery formats to Windows Explorer | [Store](https://apps.microsoft.com/detail/9NK7FSWD2HMB?cid=smo-github) |
| **[DICOM Explorer Preview](https://www.aelyo.com/DICOMExplorer/DICOMExplorerPreview.html)** | Draws CT, MR, X-ray, ultrasound and other DICOM images in Windows File Explorer, as thumbnails,  preview pane with more than 70 Details columns | [Store](https://apps.microsoft.com/detail/9PFX5ZHCVWPF?cid=smo-github) |

The *Explorer Preview* apps add thumbnails, preview and file details to Windows Explorer for formats it doesn't handle natively.
