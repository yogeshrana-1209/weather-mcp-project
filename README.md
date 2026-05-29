# 🌤️ Weather MCP Server

A Model Context Protocol (MCP) server that gives Claude real-time weather data using the **Open-Meteo API** — completely free, no API key required.

---

## Features

| Tool | Description |
|------|-------------|
| `get_current_weather` | Current temp, humidity, wind, conditions for any city |
| `get_weather_forecast` | Daily forecast for up to 16 days |
| `compare_weather` | Side-by-side comparison of two cities |

---

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Test manually
```bash
node index.js
```

### 3. Connect to Claude Desktop

Edit your Claude Desktop config file:

**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`  
**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/FULL/PATH/TO/weather-mcp-server/index.js"]
    }
  }
}
```

Restart Claude Desktop. You'll see a 🔌 icon showing the server is connected.

---

## Example Prompts to Try in Claude

- *"What's the weather in Ahmedabad right now?"*
- *"Give me a 7-day forecast for Mumbai."*
- *"Compare the weather in Delhi and Bangalore."*
- *"Will it rain in Surat this week?"*
- *"Which is hotter right now — Dubai or Chennai?"*

---

## How It Works

```
Claude Desktop
     │  (MCP stdio protocol)
     ▼
weather-mcp-server (index.js)
     │  (HTTPS)
     ▼
Open-Meteo Geocoding API  →  city name to lat/lon
Open-Meteo Forecast API   →  weather data
```

1. Claude calls a tool (e.g. `get_current_weather` with `city: "Mumbai"`)
2. The server geocodes the city name to latitude/longitude
3. It fetches weather data from Open-Meteo
4. Returns structured JSON back to Claude
5. Claude formats it into a natural language response

---

## Project Structure

```
weather-mcp-server/
├── index.js        ← MCP server + all 3 tools
├── package.json
└── README.md
```

---

## APIs Used (Both Free)

- **Open-Meteo Forecast:** `https://api.open-meteo.com/v1/forecast`
- **Open-Meteo Geocoding:** `https://geocoding-api.open-meteo.com/v1/search`

No account, no API key, no rate limit concerns for personal use.

---

## Resume Description

> Built a production-ready MCP (Model Context Protocol) server in Node.js that exposes real-time weather tools to Claude AI using the Open-Meteo API. Implemented geocoding, current conditions, multi-day forecasting, and city comparison tools following the MCP stdio transport specification.