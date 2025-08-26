# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page web application that filters Excel files by removing rows with empty "Bar Number" columns. The application runs entirely in the browser using client-side JavaScript and the SheetJS library.

## Architecture

- **index.html**: Complete single-file application containing HTML structure, CSS styling, and JavaScript logic
- **SheetJS Integration**: Uses CDN-hosted SheetJS library (xlsx.full.min.js) for Excel file processing
- **Client-side Processing**: All file operations happen in the browser - no server required

## Key Components

- **File Upload**: Supports both drag-and-drop and click-to-select file upload
- **Excel Processing**: Reads Excel files, finds "Bar Number" column, filters empty rows
- **Download System**: Generates and downloads processed files with "_filtered" suffix

## Development Notes

- No build process required - can be opened directly in browser
- Uses ES6+ JavaScript features (requires modern browser)
- CDN dependencies loaded from cdnjs.cloudflare.com
- GitHub Pages compatible (static hosting)

## Testing

To test the application:
1. Open index.html in a web browser
2. Upload an Excel file with a "Bar Number" column
3. Verify that rows with empty Bar Number values are removed
4. Check that the filtered file downloads correctly

## Deployment

For GitHub Pages deployment:
- Only index.html is required in the repository root
- No additional configuration needed