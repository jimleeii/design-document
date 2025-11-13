# File Server System (FSS) Design Document

## Document Information
- **Project**: File Server System (FSS)
- **Version**: 1.0
- **Date**: November 12, 2025
- **Technology Stack**: .NET 9+, Model Context Protocol (MCP)

---

## 1. Executive Summary

The File Server System (FSS) is an intelligent file management solution that leverages the Model Context Protocol (MCP) to enable advanced file search, content retrieval, and natural language query processing. Built on .NET 9+, FSS provides seamless integration with MCP servers and clients to deliver context-aware file operations.

---

## 2. System Overview

### 2.1 Purpose
FSS serves as a bridge between file system operations and AI-powered assistants through MCP, enabling users to search, retrieve, and query file content using natural language.

### 2.2 Key Capabilities
- **Intelligent Search**: Search files by title (filename) and content
- **Content Retrieval**: Read and extract specific information from files
- **Context-Aware Responses**: Provide relevant information based on user queries
- **MCP Integration**: Full compliance with Model Context Protocol standards

### 2.3 Technology Stack
- **.NET 9+**: Core framework
- **MCP SDK**: Model Context Protocol implementation
- **ASP.NET Core**: Web API and server infrastructure
- **Entity Framework Core**: (Optional) Database operations for indexing
- **Lucene.NET**: Full-text search capabilities
- **System.Text.Json**: JSON serialization

---

## 3. Architecture

### 3.1 High-Level Architecture
```
┌─────────────────┐
│   MCP Client    │
│  (AI Assistant) │
└────────┬────────┘
         │ MCP Protocol
         ↓
┌─────────────────────────────┐
│   FSS MCP Server            │
│  ┌──────────────────────┐   │
│  │  MCP Handler Layer   │   │
│  └──────────┬───────────┘   │
│             ↓               │
│  ┌──────────────────────┐   │
│  │   Service Layer      │   │
│  │  - Search Service    │   │
│  │  - File Service      │   │
│  │  - Query Service     │   │
│  └──────────┬───────────┘   │
│             ↓               │
│  ┌──────────────────────┐   │
│  │  Repository Layer    │   │
│  └──────────┬───────────┘   │
└─────────────┼───────────────┘
              ↓
┌─────────────────────────────┐
│      File System            │
│   (Documents, Code, etc.)   │
└─────────────────────────────┘
```

### 3.2 Component Architecture

#### 3.2.1 MCP Server Component
- Implements MCP protocol specifications
- Exposes tools, resources, and prompts
- Handles bidirectional communication

#### 3.2.2 Search Engine Component
- Full-text indexing
- Title-based search
- Content-based search
- Relevance ranking

#### 3.2.3 File Operations Component
- File reading and parsing
- Content extraction
- Metadata management
- File monitoring (optional)

#### 3.2.4 Query Processing Component
- Natural language understanding
- Intent recognition
- Response generation
- Context management

---

## 4. Core Functions

### 4.1 MCP Tools (Primary Functions)

#### 4.1.1 `search_files`
**Purpose**: Search files by title and/or content

**Input Parameters**:
- `query` (string, required): Search query
- `searchType` (enum): "title", "content", "both"
- `fileExtensions` (array): Filter by file types (e.g., [".txt", ".md", ".pdf"])
- `maxResults` (int): Maximum number of results (default: 10)
- `searchPath` (string): Root path to search

**Output**:
- Array of file metadata:
  - `filePath` (string)
  - `fileName` (string)
  - `relevanceScore` (float)
  - `snippet` (string): Preview of matching content
  - `fileSize` (long)
  - `lastModified` (datetime)

**Implementation Details**:
- Uses Lucene.NET for full-text search
- Implements TF-IDF ranking
- Supports wildcards and regex patterns

---

#### 4.1.2 `read_file`
**Purpose**: Read complete file content

**Input Parameters**:
- `filePath` (string, required): Absolute path to file
- `encoding` (string): Character encoding (default: UTF-8)
- `startLine` (int): Optional start line number
- `endLine` (int): Optional end line number

**Output**:
- `content` (string): File content
- `metadata` (object):
  - `fileName` (string)
  - `fileSize` (long)
  - `mimeType` (string)
  - `lastModified` (datetime)
  - `lineCount` (int)

**Implementation Details**:
- Supports large file handling with streaming
- Auto-detects encoding when not specified
- Handles binary file detection

---

#### 4.1.3 `extract_information`
**Purpose**: Extract specific information from a file based on user query

**Input Parameters**:
- `filePath` (string, required): Path to file
- `query` (string, required): What information to extract
- `format` (enum): "plain", "json", "markdown"

**Output**:
- `extractedInfo` (string): Extracted information
- `sourceReferences` (array): Line numbers or sections where info was found
- `confidence` (float): Confidence score of extraction

**Implementation Details**:
- Uses pattern matching and NLP techniques
- Supports structured data extraction
- Returns context around extracted information

---

#### 4.1.4 `search_in_file`
**Purpose**: Search for specific patterns within a single file

**Input Parameters**:
- `filePath` (string, required): Path to file
- `pattern` (string, required): Search pattern
- `isRegex` (bool): Whether pattern is regex
- `caseSensitive` (bool): Case-sensitive search

**Output**:
- `matches` (array):
  - `lineNumber` (int)
  - `lineContent` (string)
  - `matchPosition` (int)
  - `matchedText` (string)
- `totalMatches` (int)

---

#### 4.1.5 `list_files`
**Purpose**: List files in a directory with optional filtering

**Input Parameters**:
- `directoryPath` (string, required): Directory to list
- `recursive` (bool): Include subdirectories
- `fileExtensions` (array): Filter by extensions
- `sortBy` (enum): "name", "date", "size"
- `maxDepth` (int): Maximum recursion depth

**Output**:
- `files` (array): File information
- `directories` (array): Directory information
- `totalCount` (int)

---

### 4.2 MCP Resources

#### 4.2.1 `file://`
**Purpose**: Provide direct access to file content as a resource

**URI Format**: `file:///absolute/path/to/file`

**Capabilities**:
- Read-only access to file content
- Automatic content type detection
- Streaming for large files

---

#### 4.2.2 `search-results://`
**Purpose**: Expose search results as a persistent resource

**URI Format**: `search-results://{searchId}`

**Capabilities**:
- Cached search results
- Paginated access
- TTL-based expiration

---

### 4.3 MCP Prompts

#### 4.3.1 `find-file-by-description`
**Purpose**: Help users find files based on natural language descriptions

**Variables**:
- `description`: What the user is looking for
- `fileType`: Expected file type (optional)

---

#### 4.3.2 `summarize-file`
**Purpose**: Generate summaries of file content

**Variables**:
- `filePath`: File to summarize
- `summaryLength`: Desired summary length

---

## 5. Extended Functionality

### 5.1 Indexing System
- **Background Indexing**: Periodic file system scanning
- **Incremental Updates**: Monitor file changes (FileSystemWatcher)
- **Index Optimization**: Periodic index compaction
- **Metadata Extraction**: Store file metadata for fast searches

### 5.2 Caching Layer
- **Search Results Cache**: Cache recent search queries
- **File Content Cache**: Cache frequently accessed files
- **Eviction Policy**: LRU (Least Recently Used)
- **Configurable TTL**: Time-to-live for cached items

### 5.3 Security & Access Control
- **Path Validation**: Prevent directory traversal attacks
- **Access Control Lists**: Role-based file access
- **Audit Logging**: Track all file operations
- **Sandboxing**: Restrict access to allowed directories

### 5.4 File Type Support
- **Text Files**: .txt, .md, .log, .csv
- **Code Files**: .cs, .js, .py, .java, .cpp, etc.
- **Document Files**: .pdf, .docx, .xlsx (with parsers)
- **Configuration Files**: .json, .xml, .yaml, .ini
- **Binary Files**: Basic metadata only

### 5.5 Advanced Search Features
- **Fuzzy Search**: Handle typos and approximations
- **Boolean Operators**: AND, OR, NOT queries
- **Phrase Search**: Exact phrase matching
- **Wildcard Search**: * and ? patterns
- **Date Range Filters**: Filter by modification/creation date
- **Size Filters**: Filter by file size

### 5.6 Performance Features
- **Parallel Processing**: Multi-threaded file operations
- **Streaming**: Handle large files without loading into memory
- **Batch Operations**: Process multiple files efficiently
- **Connection Pooling**: Efficient resource management

### 5.7 Monitoring & Diagnostics
- **Health Checks**: System health endpoints
- **Performance Metrics**: Response times, throughput
- **Error Tracking**: Comprehensive error logging
- **Usage Statistics**: Track popular searches and files

### 5.8 Configuration Management
- **Indexed Directories**: Configure which directories to index
- **Excluded Patterns**: Exclude certain file patterns
- **Search Limits**: Max file size, search depth, results
- **Performance Tuning**: Thread pool size, cache size, etc.

---

## 6. MCP Integration Details

### 6.1 Server Initialization
```json
{
  "protocolVersion": "2024-11-05",
  "capabilities": {
    "tools": {},
    "resources": {
      "subscribe": true,
      "listChanged": true
    },
    "prompts": {}
  },
  "serverInfo": {
    "name": "file-server-system",
    "version": "1.0.0"
  }
}
```

### 6.2 Tool Declarations
Each tool is declared with:
- Name and description
- Input schema (JSON Schema)
- Output schema
- Error handling specifications

### 6.3 Transport Layer
- **Stdio**: Standard input/output communication
- **HTTP/SSE**: Server-Sent Events for streaming
- **WebSocket**: (Optional) Real-time bidirectional communication

---

## 7. Data Models

### 7.1 FileMetadata
```csharp
public class FileMetadata
{
    public string FilePath { get; set; }
    public string FileName { get; set; }
    public long FileSize { get; set; }
    public DateTime LastModified { get; set; }
    public DateTime CreatedDate { get; set; }
    public string MimeType { get; set; }
    public string Extension { get; set; }
    public string Hash { get; set; }
}
```

### 7.2 SearchResult
```csharp
public class SearchResult
{
    public FileMetadata FileInfo { get; set; }
    public float RelevanceScore { get; set; }
    public string Snippet { get; set; }
    public List<int> MatchingLines { get; set; }
    public Dictionary<string, object> Highlights { get; set; }
}
```

### 7.3 SearchQuery
```csharp
public class SearchQuery
{
    public string Query { get; set; }
    public SearchType Type { get; set; }
    public List<string> FileExtensions { get; set; }
    public string SearchPath { get; set; }
    public int MaxResults { get; set; }
    public DateTime? FromDate { get; set; }
    public DateTime? ToDate { get; set; }
}
```

---

## 8. API Specifications

### 8.1 MCP Tool APIs

All tools follow MCP standard format:
```json
{
  "jsonrpc": "2.0",
  "id": "unique-request-id",
  "method": "tools/call",
  "params": {
    "name": "tool_name",
    "arguments": { }
  }
}
```

### 8.2 Error Handling

Standard error codes:
- `FILE_NOT_FOUND`: File does not exist
- `ACCESS_DENIED`: Insufficient permissions
- `INVALID_PATH`: Invalid file path
- `FILE_TOO_LARGE`: File exceeds size limit
- `ENCODING_ERROR`: Cannot decode file
- `SEARCH_TIMEOUT`: Search operation timed out

---

## 9. Implementation Roadmap

### Phase 1: Core Functionality (Weeks 1-3)
- [ ] MCP server setup (.NET 9+)
- [ ] Basic file search (title-based)
- [ ] File reading functionality
- [ ] MCP tool implementations

### Phase 2: Advanced Search (Weeks 4-6)
- [ ] Lucene.NET integration
- [ ] Content-based search
- [ ] Indexing system
- [ ] Search optimization

### Phase 3: Enhanced Features (Weeks 7-9)
- [ ] Information extraction
- [ ] Advanced filtering
- [ ] Caching layer
- [ ] Performance optimization

### Phase 4: Security & Polish (Weeks 10-12)
- [ ] Access control implementation
- [ ] Security hardening
- [ ] Monitoring & logging
- [ ] Documentation & testing

---

## 10. Technology Stack Details

### 10.1 Core Dependencies
- **Microsoft.AspNetCore.App** (9.0+): Web framework
- **MCP.NET**: MCP protocol implementation
- **Lucene.Net** (4.8+): Full-text search
- **System.Text.Json**: JSON processing
- **Serilog**: Structured logging

### 10.2 Optional Dependencies
- **iTextSharp**: PDF parsing
- **NPOI**: Office document parsing
- **Markdig**: Markdown processing
- **YamlDotNet**: YAML parsing

---

## 11. Configuration Example

```json
{
  "FileServerSystem": {
    "IndexedDirectories": [
      "C:\\Documents",
      "C:\\Projects"
    ],
    "ExcludedPatterns": [
      "*.tmp",
      "node_modules",
      ".git"
    ],
    "Limits": {
      "MaxFileSize": 104857600,
      "MaxSearchResults": 100,
      "MaxSearchDepth": 10,
      "SearchTimeout": 30000
    },
    "Indexing": {
      "Enabled": true,
      "IntervalMinutes": 60,
      "MaxIndexSize": 1073741824
    },
    "Cache": {
      "Enabled": true,
      "SizeLimit": 536870912,
      "TTLMinutes": 30
    }
  }
}
```

---

## 12. Testing Strategy

### 12.1 Unit Tests
- Service layer methods
- Search algorithm accuracy
- File parsing logic
- MCP tool handlers

### 12.2 Integration Tests
- MCP protocol compliance
- End-to-end search workflows
- File system operations
- Error handling scenarios

### 12.3 Performance Tests
- Large file handling
- Concurrent search requests
- Index performance
- Memory usage profiling

---

## 13. Security Considerations

### 13.1 Path Security
- Validate all file paths
- Prevent directory traversal
- Sandbox file access
- Whitelist allowed directories

### 13.2 Content Security
- Scan for malicious content
- Limit file size
- Timeout long operations
- Rate limiting

### 13.3 Data Privacy
- No sensitive data logging
- Secure configuration storage
- Audit trail for access
- Optional encryption at rest

---

## 14. Future Enhancements

### 14.1 Short-term
- Vector-based semantic search
- Multi-language content support
- Real-time file monitoring
- Cloud storage integration (Azure, AWS S3)

### 14.2 Long-term
- AI-powered content summarization
- Duplicate file detection
- Version control integration
- Collaborative features
- Plugin architecture for custom file types

---

## 15. Conclusion

The File Server System provides a robust, MCP-compliant solution for intelligent file management and search. By leveraging .NET 9+ and the Model Context Protocol, FSS enables seamless integration with AI assistants, providing users with natural language access to their file systems.

---

## Appendix A: MCP Resources
- MCP Specification: https://modelcontextprotocol.io
- MCP GitHub: https://github.com/modelcontextprotocol
- .NET 9 Documentation: https://learn.microsoft.com/dotnet

## Appendix B: Glossary
- **MCP**: Model Context Protocol
- **FSS**: File Server System
- **TF-IDF**: Term Frequency-Inverse Document Frequency
- **NLP**: Natural Language Processing
- **TTL**: Time To Live
- **LRU**: Least Recently Used
