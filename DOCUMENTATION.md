# Code Docs AI - Technical Documentation

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [System Components](#system-components)
3. [Workflow](#workflow)
4. [API Reference](#api-reference)
5. [Core Modules](#core-modules)
6. [Algorithms](#algorithms)
7. [Configuration](#configuration)
8. [Dependencies](#dependencies)
9. [Security](#security)
10. [Testing](#testing)
11. [Limitations](#limitations)
12. [Future Scope](#future-scope)

---

## Architecture Overview

Code Docs AI follows a three-tier architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                    │
│  - User Interface                                      │
│  - File Upload (ZIP, Folder, GitHub)                   │
│  - Progress Tracking                                    │
│  - Markdown Preview                                     │
└──────────────────┬──────────────────────────────────────┘
                   │ HTTP/REST API
┌──────────────────▼──────────────────────────────────────┐
│                   Backend (FastAPI)                     │
│  - Request Handling                                     │
│  - File Management                                      │
│  - Background Tasks                                     │
│  - Status Polling                                       │
└──────────────────┬──────────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────────┐
│           Core Generator (Python)                       │
│  - Repository Scanning                                  │
│  - File Extraction & Chunking                           │
│  - LLM Integration (Groq)                               │
│  - README Generation                                    │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend Layer**
- Next.js 16.4 with App Router
- React 19.3 with TypeScript
- Tailwind CSS 4 for styling
- JSZip for client-side zip creation
- Lucide React for icons

**Backend Layer**
- FastAPI 0.115.0 for REST API
- Uvicorn 0.32.0 as ASGI server
- Python 3.10+ runtime
- Background task processing
- UUID-based project isolation

**Core Engine**
- Custom Python generator
- Groq API for LLM integration
- PyYAML for configuration
- Rich for console output
- Pathspec for pattern matching

---

## System Components

### 1. Frontend (`frontend/`)

#### `app/page.tsx`
Main application component handling:
- State management (upload, generation, progress)
- File upload handlers (ZIP, folder, GitHub)
- API communication
- Progress polling
- Markdown preview and download

**Key Functions:**
- `handleFileUpload()` - Processes ZIP file uploads
- `handleFolderUpload()` - Creates zip from selected folder
- `handleGitHubUpload()` - Submits GitHub URL to backend
- `handleGenerate()` - Initiates documentation generation
- `handleDownload()` - Downloads generated README

#### `app/layout.tsx`
Root layout with metadata and HTML structure.

#### `app/globals.css`
Global styles with dark theme (#0a0a0a background, purple accents).

### 2. Backend (`backend/`)

#### `main.py`
FastAPI application with endpoints:

**Endpoints:**
- `GET /health` - Health check
- `POST /api/upload` - Upload ZIP file
- `POST /api/upload/github` - Clone GitHub repository
- `POST /api/generate` - Start generation task
- `GET /api/status/{task_id}` - Get task status
- `GET /api/models` - List available models
- `DELETE /api/project/{project_id}` - Delete project

**Background Task:**
- `process_generation()` - Async documentation generation
  - Loads configuration
  - Processes files with LLM
  - Generates README
  - Updates task status

### 3. Core Generator (`doclify/`)

#### `utils/scanner.py`
- `scan_repo()` - Scans directory for documentation-relevant files
- Respects `.gitignore` and custom ignore patterns
- Returns structured file list

#### `utils/extract.py`
- `extract_file_content()` - Reads and chunks file content
- Handles Jupyter notebooks (code cells only)
- Validates file size (max 40k chars per chunk)

#### `utils/llm.py`
- `generate_doc()` - Sends content to Groq API
- Handles prompt types (batch_summary, final_summary)
- Returns LLM-generated summaries

#### `utils/file_utils.py`
- `load_cache()` - Loads JSON cache from `.doclify/cache.json`
- `save_cache()` - Saves cache to disk
- `clean_cache()` - Removes stale entries

#### `utils/readme.py`
- `generate_readme_file()` - Compiles final README
- Uses cached summaries
- Backs up existing README with timestamp

#### `pipelines/supervisor.py`
CLI entry point with commands:
- `init` - Initialize project
- `models` - List available models
- `run` - Generate documentation
- `set default <model>` - Set default model
- `update <path>` - Update specific files

---

## Workflow

### 1. ZIP Upload Flow

```
User uploads ZIP
    ↓
Backend saves to temp directory
    ↓
Extract ZIP to project folder
    ↓
Scan repository structure
    ↓
Create doclify.yaml
    ↓
Return project_id and file info
    ↓
User clicks "Generate"
    ↓
Start background task
    ↓
Process files with LLM
    ↓
Generate README
    ↓
Update task status to completed
    ↓
Frontend polls status
    ↓
Display README
```

### 2. Folder Selection Flow

```
User selects folder
    ↓
Frontend creates ZIP with JSZip
    ↓
Upload ZIP to backend
    ↓
(Same as ZIP upload flow)
```

### 3. GitHub Clone Flow

```
User enters GitHub URL
    ↓
Backend validates URL
    ↓
Clone repository with Git
    ↓
Scan repository structure
    ↓
Create doclify.yaml
    ↓
Return project_id and file info
    ↓
(Same as ZIP upload flow)
```

### 4. Documentation Generation Flow

```
Background task starts
    ↓
Load doclify.yaml
    ↓
Initialize cache
    ↓
For each file:
    ├─ Read file content
    ├─ Chunk if needed (max 40k chars)
    ├─ For each chunk:
    │  └─ Send to Groq API
    └─ Save summary to cache
    ↓
Save cache to disk
    ↓
Generate README from cache
    ↓
Read generated README
    ↓
Update task status
```

---

## API Reference

### POST /api/upload

Upload a ZIP file containing a project.

**Request:**
- Method: `POST`
- Content-Type: `multipart/form-data`
- Body: `file` (UploadFile)

**Response:**
```json
{
  "project_id": "uuid",
  "name": "project-name",
  "file_count": 10,
  "files": ["file1.py", "file2.py", ...]
}
```

**Error Responses:**
- `500` - Upload failed (detail in message)
- `500` - GROQ_API_KEY not configured

### POST /api/upload/github

Clone a GitHub repository.

**Request:**
- Method: `POST`
- Content-Type: `application/json`
- Body:
```json
{
  "repo_url": "https://github.com/user/repo"
}
```

**Response:**
```json
{
  "project_id": "uuid",
  "name": "repo-name",
  "file_count": 20,
  "files": ["file1.py", "file2.py", ...]
}
```

**Error Responses:**
- `400` - Invalid GitHub URL
- `500` - Git clone failed
- `500` - Clone timed out

### POST /api/generate

Start documentation generation.

**Request:**
- Method: `POST`
- Content-Type: `application/json`
- Body:
```json
{
  "project_id": "uuid",
  "model": "qwen/qwen3.8-27b"  // optional
}
```

**Response:**
```json
{
  "task_id": "uuid"
}
```

**Error Responses:**
- `404` - Project not found

### GET /api/status/{task_id}

Get generation task status.

**Response:**
```json
{
  "status": "completed",  // pending, processing, completed, failed
  "progress": 100,       // 0-100
  "message": "Documentation generated successfully",
  "readme_content": "# Project Title\n...",  // null if not completed
  "error": null
}
```

**Error Responses:**
- `404` - Task not found

### GET /api/models

List available Groq models.

**Response:**
```json
{
  "models": [
    {
      "id": "qwen/qwen3.8-27b",
      "owned_by": "Qwen",
      "context_window": 32768,
      "max_completion_tokens": 4096
    }
  ]
}
```

### DELETE /api/project/{project_id}

Delete a project and its files.

**Response:**
```json
{
  "message": "Project deleted successfully"
}
```

**Error Responses:**
- `404` - Project not found

---

## Core Modules

### Repository Scanner (`doclify/utils/scanner.py`)

**Function:** `scan_repo()`

**Purpose:** Traverse directory tree to identify documentation-relevant files.

**Algorithm:**
1. Get current working directory
2. Load ignore patterns from `.gitignore` and `Python.gitignore`
3. Walk directory recursively
4. Filter files by extension (`.py`, `.md`, `.txt`, `.ipynb`)
5. Apply ignore patterns
6. Return structured list

**Extensions Supported:**
- Python (`.py`)
- Markdown (`.md`)
- Text (`.txt`)
- Jupyter Notebooks (`.ipynb`)

### File Extractor (`doclify/utils/extract.py`)

**Function:** `extract_file_content(file_path)`

**Purpose:** Read file content and split into chunks for LLM processing.

**Algorithm:**
1. Check file size (warn if > 100KB)
2. Read file content
3. For Jupyter notebooks:
   - Extract only code cells
   - Skip markdown cells
4. Chunk content if > 40,000 characters
5. Return list of chunks

**Chunk Size:** 40,000 characters maximum per chunk

### LLM Client (`doclify/utils/llm.py`)

**Function:** `generate_doc(code_content, prompt_type, llm_config, metadata)`

**Purpose:** Send code content to Groq API for summarization.

**Parameters:**
- `code_content`: Text to process
- `prompt_type`: `batch_summary` or `final_summary`
- `llm_config`: LLMConfig with model name
- `metadata`: Additional context (project name, etc.)

**Returns:** Generated summary text

**Error Handling:**
- Retries on rate limit (429)
- Returns error message on failure
- Logs errors for debugging

### Cache Manager (`doclify/utils/file_utils.py`)

**Functions:**
- `load_cache()` - Load `.doclify/cache.json`
- `save_cache(cache)` - Save cache to disk
- `clean_cache(cache)` - Remove stale entries

**Cache Structure:**
```json
{
  "files": {
    "file1.py": "Summary of file1.py",
    "file2.py": "Summary of file2.py"
  }
}
```

### README Generator (`doclify/utils/readme.py`)

**Function:** `generate_readme_file(cache, config, llm_config, metadata)`

**Purpose:** Compile cached summaries into final README.

**Algorithm:**
1. Load prompt template from `prompts/final_summary.txt`
2. Aggregate all file summaries
3. Send to LLM with project context
4. Generate README content
5. Write to `README.md`
6. Backup previous README as `README-prev-{timestamp}.md`

---

## Algorithms

### File Scanning Algorithm

```
function scan_repo():
    cwd = get_current_directory()
    ignore_patterns = load_ignore_patterns()
    files = []

    for root, dirs, filenames in walk(cwd):
        for filename in filenames:
            if filename.matches_extension():
                filepath = join(root, filename)
                if not matches_ignore_pattern(filepath, ignore_patterns):
                    files.append(filepath)

    return {"structure": files}
```

### Content Chunking Algorithm

```
function extract_file_content(filepath):
    content = read_file(filepath)
    chunks = []

    if is_jupyter_notebook(filepath):
        content = extract_code_cells(content)

    if len(content) > 40000:
        for i in range(0, len(content), 40000):
            chunks.append(content[i:i+40000])
    else:
        chunks.append(content)

    return chunks
```

### Documentation Generation Algorithm

```
function process_generation(task_id, model):
    config = load_yaml("doclify.yaml")
    cache = load_cache()
    files = config["structure"]

    for file in files:
        chunks = extract_file_content(file)
        summaries = []

        for chunk in chunks:
            summary = generate_doc(chunk, "batch_summary", model)
            summaries.append(summary)

        cache["files"][file] = join(summaries)

    save_cache(cache)
    readme = generate_readme(cache, config, model)
    return readme
```

---

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GROQ_API_KEY` | Yes | - | Groq API key for LLM access |
| `TEMP_DIR` | No | `/tmp/codedocs_uploads` | Temporary directory for uploads |

### doclify.yaml

Created during initialization:

```yaml
project: project-name
structure:
  - src/main.py
  - src/utils.py
  - README.md
llm:
  model: qwen/qwen3.8-27b
```

**Fields:**
- `project`: Project name
- `structure`: List of files to document
- `llm.model`: AI model to use

### Backend Configuration

**CORS Origins:**
```python
allow_origins=["http://localhost:3000", "http://localhost:3001"]
```

**Temporary Directory:**
```python
TEMP_DIR = Path(tempfile.gettempdir()) / "codedocs_uploads"
```

### Frontend Configuration

**API URL:**
```typescript
const API_URL = "http://localhost:8000";
```

**Polling Interval:**
```typescript
const pollInterval = setInterval(async () => {
  // ... status check
}, 1000);  // 1 second
```

---

## Dependencies

### Backend Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| fastapi | 0.115.0 | Web framework |
| uvicorn | 0.32.0 | ASGI server |
| python-multipart | 0.0.12 | File upload handling |
| pydantic | 2.9.2 | Data validation |
| pyyaml | - | YAML configuration |
| groq | 1.7.0 | LLM API client |
| click | - | CLI framework |
| pathspec | 1.0.3+ | Pattern matching |
| rich | - | Console output |
| python-dotenv | - | Environment variables |

### Frontend Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| next | 16.4.1 | React framework |
| react | 19.3.0 | UI library |
| react-dom | 19.3.0 | DOM rendering |
| typescript | 5 | Type safety |
| tailwindcss | 4 | Styling |
| jszip | 3.10.2 | Zip creation |
| lucide-react | 1.57.0 | Icons |
| axios | 1.20.0 | HTTP client |

### System Requirements

- **Python:** 3.10 or higher
- **Node.js:** 18 or higher
- **Git:** For GitHub clone feature
- **OS:** Windows, Linux, macOS (tested on Windows)

---

## Security

### Authentication

- No user authentication currently implemented
- API key validation (GROQ_API_KEY) on server
- Recommend adding JWT/OAuth for production

### Input Validation

- GitHub URL validation (must start with `https://github.com/`)
- File type validation (ZIP only)
- Project ID validation (UUID format)
- Path traversal protection

### Data Isolation

- UUID-based project isolation
- Temporary directory for each project
- Automatic cleanup on deletion
- No cross-project data access

### Environment Variables

- API keys stored in environment variables only
- Never committed to version control
- `.env` files ignored by `.gitignore`

### CORS Configuration

- Restricted to localhost origins
- Should be configured for production domains

### File Execution Safety

- No arbitrary code execution
- Read-only file operations
- Git clone subprocess with timeout
- Sandbox for uploaded files

### Rate Limiting

- No server-side rate limiting currently
- Relies on Groq API rate limits
- Recommend implementing for production

---

## Testing

### Test Coverage

**Current Status:** No automated test suite

**Manual Testing Performed:**
- ✅ Backend health check
- ✅ ZIP upload endpoint
- ✅ GitHub clone endpoint
- ✅ Documentation generation
- ✅ Status polling
- ✅ File scanning
- ✅ README generation

### Test Cases

#### Backend Tests

1. **Health Check**
   ```bash
   curl http://localhost:8000/health
   Expected: {"status":"healthy","service":"Code Docs AI"}
   ```

2. **ZIP Upload**
   ```bash
   curl -X POST -F "file=@test.zip" http://localhost:8000/api/upload
   Expected: project_id, name, file_count
   ```

3. **GitHub Clone**
   ```bash
   curl -X POST -H "Content-Type: application/json" \
     -d '{"repo_url":"https://github.com/user/repo"}' \
     http://localhost:8000/api/upload/github
   Expected: project_id, name, file_count
   ```

4. **Generation**
   ```bash
   curl -X POST -H "Content-Type: application/json" \
     -d '{"project_id":"uuid"}' \
     http://localhost:8000/api/generate
   Expected: task_id
   ```

5. **Status Polling**
   ```bash
   curl http://localhost:8000/api/status/{task_id}
   Expected: status, progress, readme_content
   ```

#### Frontend Tests

**Manual Testing:**
- ✅ Folder selection works
- ✅ ZIP upload works
- ✅ GitHub URL input works
- ✅ Progress tracking updates
- ✅ README preview displays
- ✅ Download functionality works

### Recommendations

1. Add unit tests for core modules
2. Add integration tests for API endpoints
3. Add E2E tests with Playwright/Cypress
4. Add GitHub Actions CI/CD pipeline
5. Add load testing for concurrent requests

---

## Limitations

### Current Limitations

1. **API Rate Limits**
   - Free Groq tier: 1000 tokens/minute
   - Large projects may timeout
   - Recommendation: Use Dev Tier or process in batches

2. **File Size**
   - No explicit size limit enforced
   - Large ZIP files may cause memory issues
   - Recommendation: Add size validation (max 100MB)

3. **GitHub Access**
   - Public repositories only
   - Private repos require SSH key configuration
   - Auth tokens not supported

4. **File Types**
   - Limited to Python, Markdown, Text, Jupyter
   - Other languages not supported
   - Binary files not processed

5. **Concurrent Requests**
   - No request queue management
   - Multiple simultaneous generations may impact performance
   - Recommendation: Add task queue (Celery/Redis)

6. **Error Recovery**
   - No retry mechanism for failed generations
   - No partial result handling
   - Recommendation: Add retry logic with exponential backoff

7. **Caching**
   - Cache stored locally only
   - No cache invalidation strategy
   - No cross-session persistence

8. **Authentication**
   - No user authentication
   - No access control
   - No usage tracking

### Known Issues

1. **Windows Path Handling**
   - Backslashes in file paths may cause issues
   - Path normalization needed for cross-platform

2. **Unicode Characters**
   - Fixed in CLI, but may appear in generated content
   - Recommendation: Add content sanitization

3. **Jupyter Notebooks**
   - Only code cells processed
   - Markdown cells ignored
   - Cell outputs not analyzed

---

## Future Scope

### Short-term Enhancements

1. **Authentication System**
   - User registration/login
   - JWT token authentication
   - User-specific project history

2. **Rate Limiting**
   - Implement server-side rate limiting
   - Per-user request quotas
   - Queue management for large projects

3. **File Type Support**
   - Add JavaScript/TypeScript support
   - Add Java support
   - Add Go support
   - Add Ruby support

4. **Error Handling**
   - Retry mechanism with exponential backoff
   - Partial result recovery
   - Detailed error messages

5. **Caching Improvements**
   - Redis-based cache
   - Cache invalidation strategy
   - Cross-session persistence

### Medium-term Features

1. **Private GitHub Repos**
   - GitHub OAuth integration
   - Personal access token support
   - SSH key configuration

2. **Custom Prompts**
   - User-defined prompt templates
   - Prompt library
   - A/B testing of prompts

3. **Multi-Model Support**
   - Support for OpenAI
   - Support for Anthropic
   - Model comparison tool

4. **Export Formats**
   - PDF export
   - HTML export
   - DocBook export

5. **Collaboration**
   - Project sharing
   - Team workspaces
   - Review and approval workflow

### Long-term Vision

1. **Self-Hosted Option**
   - Docker containers
   - Kubernetes deployment
   - On-premise installation

2. **AI Model Training**
   - Fine-tune models on user data
   - Custom model deployment
   - Model marketplace

3. **Plugin System**
   - Third-party integrations
   - Custom file processors
   - Extensible architecture

4. **Analytics Dashboard**
   - Usage statistics
   - Generation quality metrics
   - Cost tracking

5. **IDE Integration**
   - VS Code extension
   - JetBrains plugin
   - GitHub Action integration

---

## Version History

### Version 0.2.2 (Current)
- Added GitHub repository clone support
- Added folder selection via browser
- Improved error handling
- Enhanced security measures

### Version 0.2.1
- Fixed Windows console encoding errors
- Added web interface with Next.js
- Added FastAPI backend
- Updated documentation

### Version 0.2.0
- Initial CLI implementation
- Core documentation generation
- Groq API integration

---

## Support and Contribution

For detailed usage instructions, see [README.md](README.md).

For bug reports and feature requests, open an issue on [GitHub](https://github.com/Madhura0807/code-docs-ai/issues).

---

**Last Updated:** November 27, 2026
