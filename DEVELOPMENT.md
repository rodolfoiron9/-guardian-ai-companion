# 🛠️ Guardian AI Companion - Development Setup Guide

Welcome to the Guardian AI Companion development environment! This guide will help you set up everything needed to contribute to this 3D animated AI companion project.

## 📋 Prerequisites

### System Requirements
- **Operating System:** Windows 10/11, macOS 10.15+, or Linux with GUI
- **Python:** 3.11 or higher (3.13 recommended)
- **Memory:** 8GB RAM minimum, 16GB+ recommended
- **Graphics:** OpenGL 3.3+ compatible GPU
- **Storage:** 2GB free space for dependencies

### Required Software
- **Git:** Latest version for version control
- **Python:** Official Python distribution
- **IDE:** VS Code recommended (with Python extension)
- **Graphics Drivers:** Latest GPU drivers for OpenGL support

## 🚀 Quick Setup

### 1. Clone the Repository
```bash
git clone https://github.com/rodolfoiron9/-guardian-ai-companion.git
cd -guardian-ai-companion
```

### 2. Create Virtual Environment
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
# Core dependencies
pip install -r requirements.txt

# Development dependencies (optional)
pip install -r requirements-dev.txt
```

### 4. Verify Installation
```bash
python main.py --version
python -c "import OpenGL.GL; print('OpenGL available')"
```

## 🔧 Development Environment Setup

### VS Code Configuration
1. Install recommended extensions:
   - Python
   - Pylance
   - Python Debugger
   - GitLens
   - Thunder Client (for API testing)

2. Open the project workspace:
   ```bash
   code .
   ```

3. Configure Python interpreter:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
   - Type "Python: Select Interpreter"
   - Choose the virtual environment interpreter

### Environment Variables
Create a `.env` file in the project root:
```env
# AI API Keys (optional for development)
GEMINI_API_KEY=your_gemini_key_here
HUGGINGFACE_API_KEY=your_hf_key_here
GITHUB_TOKEN=your_github_token_here

# Development Settings
DEBUG=true
LOG_LEVEL=DEBUG
PLUGIN_DEV_MODE=true

# 3D Graphics Settings
OPENGL_DEBUG=true
RENDER_QUALITY=medium
FPS_TARGET=60
```

## 🎯 Development Workflows

### Running the Application
```bash
# Development mode with hot reload
python main.py --dev

# Production mode
python main.py

# With specific log level
python main.py --log-level DEBUG

# Plugin development mode
python main.py --plugin-dev
```

### Testing
```bash
# Run all tests
python -m pytest tests/

# Run specific test category
python -m pytest tests/unit/
python -m pytest tests/integration/
python -m pytest tests/plugins/

# Run with coverage
python -m pytest --cov=src tests/

# Run performance tests
python -m pytest tests/performance/ -v
```

### Code Quality
```bash
# Format code
python -m black src/ tests/
python -m isort src/ tests/

# Lint code
python -m flake8 src/ tests/
python -m pylint src/

# Type checking
python -m mypy src/

# Security scanning
python -m bandit -r src/
python -m safety check
```

## 🔌 Plugin Development

### Creating a New Plugin
```bash
# Generate plugin template
python tools/create_plugin.py my_plugin_name

# This creates:
# plugins/my_plugin_name/
# ├── __init__.py
# ├── plugin.py
# ├── config.json
# ├── requirements.txt
# └── tests/
```

### Plugin Development Workflow
1. **Create Plugin Structure:**
   ```python
   from core.plugins.base_plugin import BasePlugin
   
   class MyPlugin(BasePlugin):
       def __init__(self):
           super().__init__()
           self.name = "my_plugin"
           self.version = "1.0.0"
           self.capabilities = ["custom_feature"]
   ```

2. **Test Plugin Locally:**
   ```bash
   python tools/test_plugin.py my_plugin_name
   ```

3. **Install Plugin for Testing:**
   ```bash
   python main.py --install-plugin plugins/my_plugin_name/
   ```

### Plugin Testing
```bash
# Test specific plugin
python -m pytest plugins/my_plugin_name/tests/

# Test plugin loading
python tools/validate_plugin.py my_plugin_name

# Test plugin security
python tools/security_check_plugin.py my_plugin_name
```

## 🧠 AI Integration Development

### Setting Up AI Models
```bash
# Install AI model dependencies
pip install transformers torch

# Download development models (optional)
python tools/download_models.py --dev

# Test AI integration
python tests/test_ai_integration.py
```

### Working with Different AI Providers
```python
# Example: Adding new AI provider
from core.ai.base_provider import BaseAIProvider

class CustomAIProvider(BaseAIProvider):
    def __init__(self, api_key):
        self.api_key = api_key
    
    async def generate_response(self, prompt):
        # Implementation here
        pass
```

## 🎨 3D Graphics Development

### Setting Up Graphics Development
```bash
# Install 3D development tools
pip install blender-mathutils

# Verify OpenGL setup
python tests/test_opengl.py

# Test 3D character loading
python tests/test_character_system.py
```

### 3D Asset Pipeline
1. **Character Models:** Place in `assets/models/characters/`
2. **Animations:** Place in `assets/animations/`
3. **Textures:** Place in `assets/textures/`
4. **Shaders:** Place in `assets/shaders/`

### Performance Profiling
```bash
# Profile 3D rendering
python tools/profile_3d.py

# Memory profiling
python tools/profile_memory.py

# FPS monitoring
python main.py --fps-monitor
```

## 🛡️ Security Development

### Security Testing
```bash
# Run security scan
python -m bandit -r src/

# Check dependencies
python -m safety check

# Test plugin security
python tools/security_audit.py
```

### Adding Security Features
1. **Plugin Validation:** Implement in `core/security/plugin_validator.py`
2. **Threat Detection:** Add to `core/security/threat_detector.py`
3. **Compliance Checks:** Update `core/security/compliance.py`

## 📊 Monitoring and Debugging

### Development Monitoring
```bash
# Real-time logs
tail -f logs/guardian_ai.log

# Performance monitoring
python tools/monitor_performance.py

# Resource usage
python tools/monitor_resources.py
```

### Debugging Tools
```python
# Enable debug mode
import logging
logging.basicConfig(level=logging.DEBUG)

# Memory debugging
import tracemalloc
tracemalloc.start()

# Profile specific functions
import cProfile
cProfile.run('your_function()')
```

## 🤝 Contributing Guidelines

### Before Contributing
1. **Check Issues:** Look for existing issues or create one
2. **Fork Repository:** Create your own fork
3. **Create Branch:** Use descriptive branch names
4. **Follow Standards:** Use our code style and conventions

### Code Standards
- **Python Style:** Follow PEP 8 with Black formatting
- **Documentation:** Add docstrings to all public functions
- **Testing:** Maintain >90% test coverage
- **Security:** Run security scans before committing

### Pull Request Process
1. **Update Documentation:** Include relevant docs updates
2. **Add Tests:** Cover new functionality
3. **Run Quality Checks:** Ensure all checks pass
4. **Update Changelog:** Document your changes

## 🆘 Troubleshooting

### Common Issues

#### OpenGL Not Available
```bash
# Windows: Update graphics drivers
# Ubuntu: sudo apt install python3-opengl
# macOS: Ensure Xcode command line tools installed
```

#### Virtual Environment Issues
```bash
# Delete and recreate
rm -rf .venv
python -m venv .venv
```

#### Plugin Loading Failures
```bash
# Check plugin structure
python tools/validate_plugin.py plugin_name

# Check plugin dependencies
python tools/check_plugin_deps.py plugin_name
```

### Getting Help
- **Documentation:** Check the [Project Brief](Guardian_AI_Companion_Project_Brief.md)
- **Issues:** Search [GitHub Issues](https://github.com/rodolfoiron9/-guardian-ai-companion/issues)
- **Discussions:** Join [GitHub Discussions](https://github.com/rodolfoiron9/-guardian-ai-companion/discussions)
- **Discord:** [Development Discord Server](https://discord.gg/guardian-ai) (when available)

## 📚 Additional Resources

### Learning Resources
- **3D Programming:** [LearnOpenGL](https://learnopengl.com/)
- **AI Integration:** [HuggingFace Documentation](https://huggingface.co/docs)
- **Plugin Architecture:** [Python Plugin Patterns](https://packaging.python.org/guides/creating-and-discovering-plugins/)

### Development Tools
- **3D Modeling:** Blender (free), Maya, 3ds Max
- **Texture Creation:** GIMP (free), Photoshop, Substance Painter
- **Animation:** Blender, Maya, Motion Capture tools

### Performance Optimization
- **Profiling:** cProfile, line_profiler, memory_profiler
- **3D Optimization:** GPU profilers, render analyzers
- **AI Optimization:** Model optimization, quantization tools

---

**Happy coding! 🚀**

For questions or suggestions about this setup guide, please create an issue or join our development discussions.