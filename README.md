# Hello MCP: Weather Tool

This project demonstrates a simple Model Context Protocol (MCP) server using the FastMCP framework. It provides a sample tool for retrieving weather information for a given location.

## Features
- **MCP Server**: Built with FastMCP for easy tool creation and deployment.
- **Weather Tool**: Example tool that returns a weather description for a specified location.

## Usage
1. Install dependencies as specified in `pyproject.toml` and `uv.lock`.
2. Run the server:
	```bash
	python main.py
	```
3. Use the `get_weather` tool to retrieve weather information by providing a location string.

## File Overview
- `main.py`: Entry point for the MCP server.
- `weather.py`: Contains the weather tool implementation.
- `pyproject.toml`, `uv.lock`: Project dependencies and environment management.

## Example
```python
from weather import get_weather
print(get_weather("New York"))  # Output: The weather is hot and dry
```

---

Created by Ashissau1
