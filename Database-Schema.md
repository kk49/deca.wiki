# Database Schema
deca uses a set of sqlite3 databases to store the meta data about a game and it's archives.

## Core DB
This db contains the information necessary to display, export, and import files from the archives. Changes made to this db will effect how deca accesses and displays archive content

## Cross Reference DB
This db contains information gathered during the processing of files, and can be used to find connections between files. The expectation is that people can use this to figure out more about the APEX Engine.