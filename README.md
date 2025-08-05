# ATC24 Live Tracker

🛩️ **Real-time aircraft tracking for ATC24 flight simulation server**

## Features
- **Live Aircraft Positions** - Updates every 3 seconds with real flight data
- **Radar-Style Precision** - Professional positioning inspired by 24rc.ptfs.app  
- **Controller Status** - See which airports have active air traffic controllers
- **Location Details** - Shows distance and bearing from nearest airports
- **Precision Indicators** - ● Exact, ◐ Approximate, ○ Estimated positions

## How to Use
1. **Click the green "Run" button above** to start the tracker
2. **Wait for the server to start** (may take 30-60 seconds)
3. **Click the web preview** to open the live tracker
4. **View real-time aircraft** updating every 3 seconds

## Data Sources
- Aircraft data from `24data.ptfs.app/acft-data`
- Controller data from `24data.ptfs.app/controllers`
- Professional radar positioning calculations

## Technical Details
- Built with React, TypeScript, and Express.js
- Real-time updates with TanStack Query
- Responsive design with Tailwind CSS
- Professional aviation-grade coordinate calculations

---
**Note**: This Repl goes to sleep when not used. Click "Run" to wake it up and start tracking live flights!