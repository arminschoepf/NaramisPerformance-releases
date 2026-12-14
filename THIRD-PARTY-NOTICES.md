# Komponenten Dritter in NPAnalyse

NPAnalyse.exe enthält die folgenden Komponenten. Ihre Lizenzen gelten für die jeweilige Komponente.
Stand: Version 0.24.0. `tools/release.ps1` prüft die Liste vor jedem Release gegen die tatsächlich eingebundenen Pakete.

| Komponente | Version | Lizenz | Rechteinhaber |
|---|---|---|---|
| Oracle.ManagedDataAccess.Core | 3.21.230 | Oracle Free Distribution, Hosting, and Use Terms and Conditions – vollständiger Text in `licenses/Oracle.ManagedDataAccess.Core-LICENSE.txt` | Oracle America, Inc. |
| .NET Runtime, Microsoft.Extensions.\* (Configuration, DependencyInjection, Diagnostics, FileProviders, Hosting, Hosting.WindowsServices, Logging, Options, Primitives), Microsoft.Data.Sqlite, System.CommandLine, System.Configuration.ConfigurationManager, System.Diagnostics.EventLog, System.Diagnostics.PerformanceCounter, System.DirectoryServices.Protocols, System.Formats.Asn1, System.Memory, System.Security.Cryptography.Pkcs, System.Security.Cryptography.ProtectedData, System.ServiceProcess.ServiceController | 8.0.x / 6.0.x / 2.0.0 / 4.6.0 | MIT | .NET Foundation and Contributors / Microsoft Corporation |
| Serilog, Serilog.Extensions.Hosting, Serilog.Extensions.Logging, Serilog.Sinks.Console, Serilog.Sinks.File | 4.0.0 / 8.0.0 / 6.0.0 | Apache-2.0 | Serilog Contributors |
| SQLitePCLRaw (core, bundle_e_sqlite3, lib.e_sqlite3, provider.e_sqlite3) | 2.1.6 | Apache-2.0 | SourceGear, LLC |
| SQLite (in e_sqlite3) | – | Public Domain | – |
| YamlDotNet | 16.3.0 | MIT | Antoine Aubry and contributors |
| Chart.js (in die HTML-Berichte eingebettet) | 4.4.1 | MIT | Chart.js Contributors |

## MIT License

```
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## Apache License 2.0

Serilog und SQLitePCLRaw stehen unter der Apache License, Version 2.0: https://www.apache.org/licenses/LICENSE-2.0.
Der vollständige Text liegt in `licenses/Apache-2.0.txt`. Die Komponenten werden unverändert genutzt.
