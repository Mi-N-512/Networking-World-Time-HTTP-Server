# World Time HTTP Server

A dependency-free .NET web server built directly on TCP sockets. It manually parses HTTP requests, serves an auto-refreshing world clock, lets visitors select cities from several regions, and provides a colour-coded regional overview at `/regions`.

## Requirements

- .NET 8 SDK
- IANA time-zone data available to .NET
- TCP port 8080 available

## Setup and run

```bash
dotnet restore
dotnet run
```

Open `http://127.0.0.1:8080` in a browser. Use the city links on the home page or visit `http://127.0.0.1:8080/regions` for the regional dashboard. Stop the server with Ctrl+C.

## Project structure

- `Program.cs` — city/time-zone data, raw HTTP handling, routing, and HTML generation.
- `Prac3.csproj` — .NET 8 project configuration.

## Category

Computer Networks — HTTP Servers
