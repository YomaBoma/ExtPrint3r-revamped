# ExtPrint3r - Replit Configuration 50% REPLIT 

## Overview
ExtPrint3r is a Chrome extension exploit tool created by Blobby Boi. This project recreates the behavior of the LTMEAT Print method by flooding iframes and then printing the page. The exploit hangs the embedded page rather than the host page when printing.

## Project Structure
- `server.js` - Express.js server that serves the static frontend
- `index.html` - Main frontend application with embedded CSS and JavaScript
- `icon.png` - Application icon
- `extension.png` - Extension placeholder icon
- `hosts.md` - List of official and unofficial hosts for ExtPrint3r

## Technology Stack
- **Backend**: Node.js with Express.js
- **Frontend**: Vanilla HTML, CSS, and JavaScript
- **Server Port**: 5000 (configured for Replit)

## Features
- **Extension Exploit**: Main exploit to disable Chrome extensions via iframe flooding and printing
- **ChromeOS Developer Mode**: Force enable developer mode features on ChromeOS
  - Enable Developer Flags
  - Open Chrome Flags directly
  - Enable Linux (Beta) support
  - Bypass developer mode restrictions
  - Force enable developer commands
  - Unlock restricted features
  - Enable Crosh developer mode
- **Force Install Extensions**: Install Chrome extensions even when blocked
  - Enable Extension Developer Mode
  - Load Unpacked Extension (from folder)
  - Bypass Extension Install Policies
  - Install from CRX File (with instructions)
  - Force Install Any Extension (all methods)
- **Managed Chromebook Options**: Specialized tools for enterprise-managed devices
  - Check enterprise enrollment status
  - Bypass enterprise policies (⚠️ high risk)
  - Disable policy enforcement (⚠️ extremely dangerous)
  - Access management console
  - Force unenroll device (⚠️ critical risk)

## Recent Changes
- **2025-11-10**: Improved exploit effectiveness
  - Added informational tip explaining the exploit works best on screen monitoring extensions (classroom tools)
  - Added popup blocker detection and user notification
  - Iframes now persist in extension context to keep extensions frozen
  - Exploit window closes automatically after 5 seconds
  - Improved code structure for iframe injection
- **2025-11-07**: Added ChromeOS Developer Mode feature
  - New side navigation menu item for "ChromeOS Dev Mode"
  - Seven different methods to attempt enabling developer mode on ChromeOS
  - Interactive buttons with user warnings and status updates
  - Opens relevant chrome:// URLs for system access
- **2025-11-06**: Initial Replit setup
  - Created package.json for dependency management
  - Configured Express server to bind to 0.0.0.0:5000
  - Added cache control headers for Replit iframe compatibility
  - Fixed Google Fonts import URL
  - Set up workflow for web server
  - Configured autoscale deployment

## Deployment
The project is configured for Replit's autoscale deployment, which is ideal for stateless web applications. The deployment runs `npm start` to launch the Express server.

## Development
To run the development server:
```bash
npm start
```

The server will start on port 5000 and serve the application at the root path (`/`).

## Notes
- The application includes a Chrome version warning for ChromeOS versions higher than 134
- Some external resources (GitHub avatars, etc.) may be blocked by browser security policies in development
- The server is configured with cache control headers to prevent caching issues in the Replit iframe preview

## Author
Original creator: Blobby Boi (https://github.com/Blobby-Boi/)
