# Welcome to the DAF wiki!

## What is DAF?
- DAF stands for Dev Application Framework
- DAF is designed for rapidly building/prototyping web apps in C/C++. It is also very designed to be very fast and secure.
- DAF is designed to be extremely easy to use, meaning that you can focus on coding the internals of your application

## What does DAF consist of?
- DAF consists of a POSIX TCP server
- DAF consists of an HTTP server, built atop the TCP server
- DAF is a server class built atop the HTTP server

## What are the dependencies?
- C++11 compiler is required to compile the server
  - C++11 was chosen because it makes it much easier to do some complex things such as threading cross-platform
- POSIX-compliant operating system/environment
  - This server was written in Linux. It will compile and run under Windows, but some of the optimizations are disabled because Windows does not completely support them.
  - Try to use Linux or Macintosh
- Threading library
  - Statically-linked pthread library (-pthread) on platforms other than Windows

## How to get started?
1. Download all the source files for DAF
2. Create a C++(11) project in your IDE. If using command line tools such as G++, just add the source files into the compilation unit
3. Compile

That will compile successfully and you will have a useless application based off DAF. Time to make it not useless :)

- The default `int main(int argc, char** argv)` is in _main.cpp_
- Feel free to rename or delete _main.cpp_. Just make sure the `int main(int argc, char** argv)` function is defined somewhere in the compilation unit
- Use the API as defined below

## API?
Of course, that's the main purpose of this wiki!

### Main classes

__ApplicationServer.h__
`class daf::ApplicationServer`
This class is a wrapper around daf::HttpServer. This makes it easy to create a web app like a puzzle.

`class daf::Hostname`
This class is what `daf::ApplicationServer` stores. In HTTP 1.1+ requests, there is a `Host` field. This allows the server to figure out what domain the client is requesting. `daf::Hostname` allows you to select which `Host`names to execute on.