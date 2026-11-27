# Code Docs AI

<div align="center">

**AI-Powered Documentation Generator for Your Codebase**

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-AGPL%20v3-green.svg)](LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-red.svg)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16.4-black.svg)](https://nextjs.org/)

Generate comprehensive Markdown documentation from your codebase using AI. Upload projects via ZIP, folder selection, or GitHub repository URL.

</div>

---

## Overview

Code Docs AI is a full-stack web application that analyzes your source code and automatically generates professional README.md documentation. It supports multiple input methods, processes files intelligently, and produces clean, structured documentation ready for GitHub and other platforms.

### Key Features

- **Multiple Input Methods**
  - 📦 Upload ZIP files containing your project
  - 📁 Select local folders directly from your browser
  - 🔗 Clone GitHub repositories via URL

- **Smart Code Analysis**
  - Scans project structure respecting `.gitignore` rules
  - Processes Python, Markdown, Text, and Jupyter Notebook files
  - Extracts and chunks code for efficient processing
  - Maintains cache for incremental updates

- **AI-Powered Generation**
  - Uses Groq API for intelligent summarization
  - Generates file-level documentation
  - Compiles comprehensive project README
  - Supports multiple AI models

- **Modern Web Interface**
  - Premium dark developer-tool aesthetic
  - Real-time progress tracking
  - Responsive design (desktop, tablet, mobile)
  - Download generated documentation instantly

---

## Screenshots

> [!NOTE]
> Screenshots will be added soon. The application features a clean, dark-themed interface with a hero section, file upload options, progress tracking, and markdown preview.

---

## Tech Stack

### Backend
- **Python 3.10+** - Core runtime
- **FastAPI 0.115.0** - Web framework
- **Uvicorn 0.32.0** - ASGI server
- **Groq API** - AI/LLM provider
- **PyYAML** - Configuration management
- **Pydantic** - Data validation

### Frontend
- **Next.js 16.4** - React framework
- **React 19.3** - UI library
- **TypeScript 5** - Type safety
- **Tailwind CSS 4** - Styling
- **JSZip** - Client-side zip creation
- **Lucide React** - Icons

### Core Engine
- **Python Generator** - Documentation generation pipeline
- **Rich** - Console output formatting
- **Click** - CLI framework
- **Pathspec** - Pattern matching

---

## Prerequisites

- **Python 3.10 or higher** (tested with 3.11.9)
- **Node.js 18 or higher**
- **Git** (for GitHub clone feature)
- **Groq API Key** - Get free at [console.groq.com](https://console.groq.com/)

---

## Quick Start

### Option 1: Using the Web Application

1. **Clone the repository**
   ```bash
   git clone https://github.com/Madhura0807/code-docs-ai.git
   cd code-docs-ai
   ```

2. **Set up Python environment**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # On Windows
   source .venv/bin/activate  # On Linux/Mac
   pip install -e ".[web]"
   ```

3. **Set your Groq API key**
   ```powershell
   # Windows PowerShell
   $env:GROQ_API_KEY="your_groq_api_key_here"

   # Linux/Mac
   export GROQ_API_KEY="your_groq_api_key_here"
   ```

4. **Start the backend**
   ```bash
   python backend/main.py
   ```

5. **Set up the frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Option 2: Using the Startup Script (Windows)

```powershell
# Edit start.bat to add your GROQ_API_KEY
# Then run:
start.bat
```

This will automatically start both backend and frontend servers.

### Option 3: Using the CLI Tool

```bash
# Install
pip install code-docs-ai

# Set API key
export GROQ_API_KEY="your_groq_api_key"

# Initialize project
doclify init

# Generate documentation
doclify run
```

---

## Usage

### Web Application

1. **Choose an input method:**
   - Click "Select Folder" to choose a local directory
   - Click "Upload Zip" to upload a compressed project
   - Enter a GitHub URL and click "Clone Repo"

2. **Review detected files**
   - The system scans your project and displays file count
   - Preview shows detected source files

3. **Generate documentation**
   - Click "Generate Documentation"
   - Monitor real-time progress (0-100%)
   - Wait for AI processing to complete

4. **Download results**
   - Preview generated Markdown
   - Click "Download README.md"
   - Save to your project directory

### CLI Tool

```bash
# Initialize in your project directory
doclify init

# List available AI models
doclify models

# Set default model
doclify set default qwen/qwen3.8-27b

# Generate documentation
doclify run

# Update specific file
doclify update path/to/file.py

# Update all files matching pattern
doclify update "*.py"
```

---

## API Endpoints

### Backend API (FastAPI)

- `GET /health` - Health check
- `POST /api/upload` - Upload ZIP file
- `POST /api/upload/github` - Clone GitHub repository
- `POST /api/generate` - Start documentation generation
- `GET /api/status/{task_id}` - Get generation status
- `GET /api/models` - List available AI models
- `DELETE /api/project/{project_id}` - Delete project

### Example API Usage

```bash
# Upload ZIP file
curl -X POST -F "file=@project.zip" http://localhost:8000/api/upload

# Clone GitHub repository
curl -X POST -H "Content-Type: application/json" \
  -d '{"repo_url":"https://github.com/user/repo"}' \
  http://localhost:8000/api/upload/github

# Start generation
curl -X POST -H "Content-Type: application/json" \
  -d '{"project_id":"uuid"}' \
  http://localhost:8000/api/generate

# Check status
curl http://localhost:8000/api/status/{task_id}
```

---

## Architecture

```
code-docs-ai/
├── backend/              # FastAPI backend
│   ├── main.py          # API endpoints and background tasks
│   └── requirements.txt # Python dependencies
├── frontend/            # Next.js frontend
│   ├── app/
│   │   ├── page.tsx     # Main application page
│   │   ├── layout.tsx   # Root layout
│   │   └── globals.css  # Global styles
│   └── package.json     # Node dependencies
├── doclify/             # Core Python generator
│   ├── components/      # CLI command handlers
│   ├── config/          # Configuration constants
│   ├── pipelines/       # Main entry point
│   ├── prompts/         # LLM prompt templates
│   ├── schema/          # Pydantic models
│   └── utils/           # Core utilities
├── start.bat            # Windows startup script
└── pyproject.toml      # Python package configuration
```

### Workflow

1. **Input Processing**
   - ZIP files are extracted to temporary directory
   - Folders are zipped client-side and uploaded
   - GitHub repos are cloned via Git

2. **Scanning**
   - Project structure is analyzed
   - Files are filtered by extension and ignore rules
   - Configuration file (`doclify.yaml`) is created

3. **Generation**
   - Files are read and chunked (max 40k chars)
   - Each chunk is sent to Groq API for summarization
   - Results are cached in local JSON file

4. **Compilation**
   - Cached summaries are aggregated
   - Final README is generated via LLM
   - Previous README is backed up with timestamp

---

## Configuration

### Environment Variables

```bash
# Required
GROQ_API_KEY=your_groq_api_key_here

# Optional (default values shown)
TEMP_DIR=/tmp/codedocs_uploads
```

### doclify.yaml

Created automatically during initialization:

```yaml
project: your-project-name
structure:
  - file1.py
  - file2.py
  - README.md
llm:
  model: qwen/qwen3.8-27b
```

---

## Supported File Types

- **Python** (`.py`)
- **Markdown** (`.md`)
- **Text** (`.txt`)
- **Jupyter Notebooks** (`.ipynb`)

Additional file types can be added by modifying the scanner configuration.

---

## Limitations

- **API Rate Limits**: Free Groq tier has 1000 tokens/minute limit
  - Larger projects may require Dev Tier upgrade
  - Process in smaller batches if rate limited

- **File Size**: No explicit size limit enforced
  - Recommendation: Keep ZIP files under 100MB
  - Large projects may take several minutes

- **AI Models**: Only Groq models are supported
  - Model selection via CLI or API
  - Default: `qwen/qwen3.8-27b`

- **GitHub Access**: Public repositories only
  - Private repos require SSH key configuration
  - Auth tokens not currently supported

---

## Security

- UUID-based project isolation
- Temporary directory cleanup after processing
- No arbitrary code execution
- API keys stored in environment variables only
- Path traversal protection
- CORS configuration for frontend-backend communication
- Input validation on all endpoints

---

## Development

### Running Tests

```bash
# Backend tests (when available)
pytest backend/tests/

# Frontend tests (when available)
cd frontend
npm test
```

### Building for Production

```bash
# Frontend
cd frontend
npm run build
npm start

# Backend
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'feat: add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please open an issue before making major changes.

---

## License

This project is licensed under the GNU Affero General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

---

## Support

- **GitHub Issues**: [Report bugs and request features](https://github.com/Madhura0807/code-docs-ai/issues)
- **Documentation**: See [DOCUMENTATION.md](DOCUMENTATION.md) for technical details

---

## Acknowledgments

- Built with [FastAPI](https://fastapi.tiangolo.com/) and [Next.js](https://nextjs.org/)
- Powered by [Groq API](https://console.groq.com/)
- Icons by [Lucide](https://lucide.dev/)

---

<div align="center">

**Made with ❤️ by Madhura Kale**

[⭐ Star this repo](https://github.com/Madhura0807/code-docs-ai) if it helped you!

</div>
