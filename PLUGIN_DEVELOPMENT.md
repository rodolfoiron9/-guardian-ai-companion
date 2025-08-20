# 🔌 Plugin Development Guide

## Overview

Guardian AI Companion's plugin system allows developers to extend the AI companion's capabilities with custom features. This guide covers everything from basic plugin creation to advanced integration patterns.

## Plugin Architecture

### Core Concepts

- **Hot-Pluggable**: Plugins can be installed/uninstalled without restarting
- **Security-First**: All plugins undergo security validation
- **Event-Driven**: Plugins respond to companion events and user interactions
- **API-Rich**: Comprehensive API for companion integration

### Plugin Types

1. **Utility Plugins**: Add new capabilities (weather, calculator, etc.)
2. **Integration Plugins**: Connect to external services (GitHub, Discord, etc.)
3. **Interface Plugins**: Modify the companion's appearance or behavior
4. **AI Enhancement Plugins**: Extend AI capabilities with specialized models

## Quick Start

### 1. Generate Plugin Template

```bash
python tools/create_plugin.py my_awesome_plugin
```

This creates:
```
plugins/my_awesome_plugin/
├── __init__.py           # Plugin initialization
├── plugin.py             # Main plugin class
├── config.json           # Plugin configuration
├── requirements.txt      # Plugin dependencies
├── README.md            # Plugin documentation
└── tests/               # Plugin tests
    ├── __init__.py
    └── test_plugin.py
```

### 2. Basic Plugin Structure

```python
# plugins/my_awesome_plugin/plugin.py
from core.plugins.base_plugin import BasePlugin
from core.api.companion_api import CompanionAPI

class MyAwesomePlugin(BasePlugin):
    def __init__(self):
        super().__init__()
        self.name = "my_awesome_plugin"
        self.version = "1.0.0"
        self.description = "An awesome plugin that does amazing things"
        self.author = "Your Name"
        self.capabilities = ["text_processing", "api_integration"]
        
    async def initialize(self, companion_api: CompanionAPI):
        """Called when plugin is loaded"""
        self.companion = companion_api
        await self.companion.speak("My awesome plugin is ready!")
        
    async def handle_command(self, command: str, params: dict):
        """Handle user commands directed to this plugin"""
        if command == "greet":
            return await self.greet_user(params.get("name", "friend"))
        elif command == "status":
            return self.get_plugin_status()
        
    async def greet_user(self, name: str):
        response = f"Hello {name}! This is my awesome plugin speaking."
        await self.companion.speak(response)
        return {"message": response, "success": True}
    
    def get_plugin_status(self):
        return {
            "status": "active",
            "features": self.capabilities,
            "version": self.version
        }
```

### 3. Plugin Configuration

```json
// plugins/my_awesome_plugin/config.json
{
    "name": "my_awesome_plugin",
    "version": "1.0.0",
    "description": "An awesome plugin that does amazing things",
    "author": "Your Name",
    "license": "MIT",
    "homepage": "https://github.com/yourname/my-awesome-plugin",
    "capabilities": [
        "text_processing",
        "api_integration"
    ],
    "permissions": [
        "network_access",
        "file_read"
    ],
    "settings": {
        "api_key": {
            "type": "string",
            "required": false,
            "description": "API key for external service"
        },
        "enabled_features": {
            "type": "array",
            "default": ["feature1", "feature2"],
            "description": "List of enabled features"
        }
    },
    "commands": [
        {
            "name": "greet",
            "description": "Greet a user by name",
            "parameters": {
                "name": {
                    "type": "string",
                    "required": false,
                    "description": "Name to greet"
                }
            }
        }
    ]
}
```

## Advanced Plugin Development

### Event System Integration

```python
from core.events import EventType

class AdvancedPlugin(BasePlugin):
    async def initialize(self, companion_api):
        self.companion = companion_api
        
        # Subscribe to companion events
        await self.companion.events.subscribe(
            EventType.USER_MESSAGE, 
            self.on_user_message
        )
        await self.companion.events.subscribe(
            EventType.COMPANION_IDLE, 
            self.on_companion_idle
        )
    
    async def on_user_message(self, event_data):
        """React to user messages"""
        message = event_data["message"]
        if "weather" in message.lower():
            await self.provide_weather_info()
    
    async def on_companion_idle(self, event_data):
        """Do something when companion is idle"""
        await self.companion.animate("thinking")
```

### Companion API Integration

```python
class CompanionIntegrationPlugin(BasePlugin):
    async def initialize(self, companion_api):
        self.companion = companion_api
        
    async def change_companion_mood(self, mood: str):
        """Change the companion's mood and appearance"""
        await self.companion.set_mood(mood)
        await self.companion.animate(f"transition_to_{mood}")
        
    async def add_visual_effect(self, effect_name: str):
        """Add visual effects to the companion"""
        await self.companion.effects.add(effect_name, duration=3.0)
        
    async def modify_appearance(self, changes: dict):
        """Modify companion's appearance"""
        await self.companion.appearance.update(changes)
```

### External API Integration

```python
import aiohttp
from core.security.api_validator import validate_api_response

class APIIntegrationPlugin(BasePlugin):
    def __init__(self):
        super().__init__()
        self.api_base_url = "https://api.example.com"
        
    async def fetch_external_data(self, endpoint: str):
        """Safely fetch data from external API"""
        async with aiohttp.ClientSession() as session:
            try:
                async with session.get(f"{self.api_base_url}/{endpoint}") as response:
                    data = await response.json()
                    
                    # Validate response for security
                    validated_data = validate_api_response(data)
                    return validated_data
                    
            except Exception as e:
                await self.companion.log_error(f"API request failed: {e}")
                return None
```

## Security Guidelines

### Input Validation

```python
from core.security.input_validator import sanitize_input, validate_command

class SecurePlugin(BasePlugin):
    async def handle_command(self, command: str, params: dict):
        # Validate and sanitize all inputs
        safe_command = validate_command(command)
        safe_params = {k: sanitize_input(v) for k, v in params.items()}
        
        # Proceed with safe data
        return await self.process_safe_command(safe_command, safe_params)
```

### Permission Management

```python
from core.security.permissions import requires_permission

class PermissionAwarePlugin(BasePlugin):
    @requires_permission("network_access")
    async def make_network_request(self, url: str):
        """This method requires network access permission"""
        # Implementation here
        pass
    
    @requires_permission("file_write")
    async def save_to_file(self, filename: str, data: str):
        """This method requires file write permission"""
        # Implementation here
        pass
```

## Testing Your Plugin

### Unit Tests

```python
# plugins/my_awesome_plugin/tests/test_plugin.py
import pytest
from unittest.mock import AsyncMock, MagicMock
from plugins.my_awesome_plugin.plugin import MyAwesomePlugin

@pytest.fixture
def plugin():
    return MyAwesomePlugin()

@pytest.fixture
def mock_companion_api():
    api = MagicMock()
    api.speak = AsyncMock()
    api.log_error = AsyncMock()
    return api

@pytest.mark.asyncio
async def test_plugin_initialization(plugin, mock_companion_api):
    await plugin.initialize(mock_companion_api)
    assert plugin.companion == mock_companion_api
    mock_companion_api.speak.assert_called_once()

@pytest.mark.asyncio
async def test_greet_command(plugin, mock_companion_api):
    await plugin.initialize(mock_companion_api)
    result = await plugin.handle_command("greet", {"name": "Alice"})
    
    assert result["success"] is True
    assert "Alice" in result["message"]
    mock_companion_api.speak.assert_called()
```

### Integration Tests

```python
import pytest
from core.plugin_manager import PluginManager
from core.companion import GuardianCompanion

@pytest.mark.asyncio
async def test_plugin_integration():
    companion = GuardianCompanion()
    plugin_manager = PluginManager(companion)
    
    # Load plugin
    await plugin_manager.load_plugin("my_awesome_plugin")
    
    # Test plugin functionality
    result = await plugin_manager.execute_command(
        "my_awesome_plugin", 
        "greet", 
        {"name": "Test User"}
    )
    
    assert result["success"] is True
```

## Publishing Your Plugin

### 1. Plugin Validation

```bash
# Validate plugin structure
python tools/validate_plugin.py plugins/my_awesome_plugin/

# Run security checks
python tools/security_check_plugin.py plugins/my_awesome_plugin/

# Test plugin loading
python tools/test_plugin_loading.py plugins/my_awesome_plugin/
```

### 2. Documentation Requirements

Create a comprehensive README.md:

```markdown
# My Awesome Plugin

## Description
Brief description of what your plugin does.

## Features
- Feature 1: Description
- Feature 2: Description

## Installation
\`\`\`bash
# Install via Guardian AI plugin manager
guardian-ai install my-awesome-plugin
\`\`\`

## Configuration
Describe any configuration options.

## Usage
Show examples of how to use the plugin.

## API Reference
Document any exposed APIs.

## Contributing
How others can contribute to your plugin.
```

### 3. Package for Distribution

```bash
# Create plugin package
python tools/package_plugin.py plugins/my_awesome_plugin/

# This creates:
# dist/my_awesome_plugin-1.0.0.gap (Guardian AI Plugin file)
```

## Plugin Marketplace Submission

### 1. Submission Requirements

- ✅ Plugin passes all validation tests
- ✅ Comprehensive documentation
- ✅ Security audit completed
- ✅ Test coverage >80%
- ✅ Compatible with latest Guardian AI version

### 2. Submission Process

1. Fork the [plugin marketplace repository](https://github.com/rodolfoiron9/guardian-ai-plugins)
2. Add your plugin to the `plugins/` directory
3. Update the marketplace catalog
4. Submit a pull request
5. Wait for review and approval

## Best Practices

### Code Quality
- Follow PEP 8 style guidelines
- Use type hints throughout your code
- Write comprehensive docstrings
- Maintain high test coverage

### Performance
- Use async/await for I/O operations
- Implement proper error handling
- Cache frequently accessed data
- Monitor resource usage

### User Experience
- Provide clear error messages
- Implement progress indicators for long operations
- Respect user preferences and settings
- Offer helpful documentation

### Security
- Validate all inputs rigorously
- Use secure communication protocols
- Minimize required permissions
- Follow principle of least privilege

## Common Patterns

### Configuration Management

```python
class ConfigurablePlugin(BasePlugin):
    def __init__(self):
        super().__init__()
        self.config = self.load_config()
    
    def load_config(self):
        # Load from config.json with fallbacks
        return {
            "api_endpoint": self.get_setting("api_endpoint", "https://default.api"),
            "timeout": self.get_setting("timeout", 30),
            "enabled_features": self.get_setting("enabled_features", [])
        }
```

### State Management

```python
class StatefulPlugin(BasePlugin):
    def __init__(self):
        super().__init__()
        self.state = {"initialized": False, "data_cache": {}}
    
    async def save_state(self):
        await self.companion.storage.save(f"{self.name}_state", self.state)
    
    async def load_state(self):
        self.state = await self.companion.storage.load(f"{self.name}_state", {})
```

### Async Background Tasks

```python
import asyncio

class BackgroundTaskPlugin(BasePlugin):
    def __init__(self):
        super().__init__()
        self.background_task = None
    
    async def initialize(self, companion_api):
        self.companion = companion_api
        self.background_task = asyncio.create_task(self.background_worker())
    
    async def background_worker(self):
        while True:
            await self.do_background_work()
            await asyncio.sleep(60)  # Run every minute
    
    async def cleanup(self):
        if self.background_task:
            self.background_task.cancel()
```

## Troubleshooting

### Common Issues

**Plugin Not Loading**
- Check plugin.py syntax
- Verify config.json format
- Ensure all dependencies are installed

**Permission Denied**
- Review required permissions in config.json
- Check that plugin requests appropriate permissions

**API Integration Failing**
- Validate API endpoints and authentication
- Check network connectivity
- Review rate limiting

### Debugging Tools

```python
# Enable debug logging
import logging
logging.getLogger("guardian_ai.plugins").setLevel(logging.DEBUG)

# Use companion's debug features
await self.companion.debug.log("Debug message", level="INFO")
await self.companion.debug.trace_execution()
```

## Community Resources

- **Plugin Examples**: [GitHub Repository](https://github.com/rodolfoiron9/guardian-ai-plugin-examples)
- **Developer Discord**: [Join the community](https://discord.gg/guardian-ai-dev)
- **Documentation**: [Full API Reference](https://docs.guardian-ai.dev)
- **Support Forum**: [Get help](https://github.com/rodolfoiron9/-guardian-ai-companion/discussions)

---

Happy plugin development! 🚀