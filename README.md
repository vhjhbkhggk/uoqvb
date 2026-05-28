# TechResources Navigator

A curated technical resource aggregation and navigation platform designed for developers, system administrators, and technical researchers who need to maintain an organized collection of external tools, reference materials, and service endpoints. The project addresses the common challenge of scattered bookmarks, forgotten service URLs, and inconsistent documentation access by providing a structured, version-controlled, and machine-readable index of technical resources across multiple domains. Target users include DevOps engineers managing heterogeneous infrastructure stacks, security researchers tracking multiple threat intelligence feeds, and full-stack developers who regularly interact with third-party APIs and administrative panels.

## 功能概览

- **Bulk Resource Import** - Parse and validate URL lists from plain text, CSV, or JSON formats with automatic protocol normalization and duplicate detection
- **Categorized Indexing** - Assign each resource to predefined taxonomies including monitoring, logging, CI/CD, documentation, and administrative interfaces
- **Health Checking** - Periodic HTTP/HTTPS reachability tests with configurable timeout thresholds and retry policies
- **Metadata Enrichment** - Extract title, description, and favicon from each resource using parallelized HTTP requests with user-agent rotation
- **Export Pipeline** - Generate static HTML, Markdown table, or JSON schema outputs suitable for embedding in internal wikis or README files
- **Tag Filtering** - Apply inclusion and exclusion filters with regex support for targeted resource views

## 应用场景

- **Multi-Environment Service Registry** - Maintain a single source of truth for staging, production, and development URLs across twelve microservices, reducing onboarding time for new team members from two days to two hours.
- **Pentest Asset Collection** - Aggregate target domains, administrative login portals, and API endpoints during reconnaissance phase, enabling automated screenshot capture and port scanning workflows.
- **Offline Documentation Mirror** - Generate printable or downloadable resource lists for air-gapped environments where external DNS resolution is unavailable during maintenance windows.
- **Compliance Artifact Generation** - Produce timestamped snapshots of approved external service endpoints for SOC2 or ISO27001 audits, demonstrating change control over third-party integrations.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/techresources-navigator/tn-core.git
cd tn-core

# Install Python dependencies using pip with virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run the ingestion pipeline with sample resource list
python src/importer.py --input samples/url-list.txt --output index.json

# Start the lightweight web viewer on port 8080
python src/server.py --port 8080 --data index.json
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.9+ | Core runtime for import and validation modules |
| requests | 2.28+ | HTTP library for health checks and metadata fetching |
| pydantic | 2.0+ | Data validation and settings management using Python type hints |
| beautifulsoup4 | 4.12+ | HTML parsing for title and description extraction |
| aiohttp | 3.8+ | Asynchronous HTTP client for concurrent resource checking |
| pytest | 7.0+ | Required only for running unit and integration test suites |
| markdown | 3.4+ | Export pipeline HTML generation from markdown templates |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-manual/import-formats.md | How to structure CSV/JSON input files and which fields are mandatory |
| 运维指南 | docs/operations/health-check-config.md | What are the recommended timeout values for different network environments |
| 开发者文档 | docs/development/plugin-system.md | How to write custom exporters for Confluence or Notion integrations |
| API 参考 | docs/api/rest-endpoints.md | Which HTTP methods and response codes the internal server implements |
| 故障排查 | docs/troubleshooting/ssl-errors.md | Why certain HTTPS resources fail validation despite being reachable via browser |

## 资源列表

以下为项目收录的外部资源索引，按功能类别划分。所有 URL 严格保持原始格式。

管理面板类

https://www.nachula.net

医疗系统类

https://www.dwxdyrmyy.com

能源技术类

https://www.yaoneng.net

预订服务类

https://www.hughesbooking.com

综合资讯类

https://www.czzyl.com

## 项目结构

```
tn-core/
├── src/                           # Core source code modules
│   ├── importer.py                # Main entry point for URL ingestion pipeline
│   ├── validator.py               # Protocol, syntax, and reachability checks
│   ├── metadata.py                # Asynchronous favicon/title fetcher with caching
│   ├── exporters/                 # Output formatting modules
│   │   ├── markdown.py            # Converts index to GitHub-flavored markdown tables
│   │   └── json_schema.py         # Generates JSON Schema v4 compliant output
│   └── web/                       # Built-in static web server components
│       ├── server.py              # Bottle/Flask-like lightweight HTTP handler
│       └── templates/             # Jinja2 HTML templates for resource rendering
├── tests/                         # Unit and integration test suites
│   ├── test_validator.py          # 94% coverage on URL parsing edge cases
│   └── fixtures/                  # Sample inputs for regression testing
│       └── malformed-urls.txt     # 23 test cases with invalid protocols
├── docs/                          # Comprehensive documentation as listed above
├── samples/                       # Example resource lists for demonstration
│   └── prod-endpoints.csv         # Real-world usage with 50+ internal URLs
├── requirements.txt               # Production dependency lockfile
├── requirements-dev.txt           # Additional dependencies for development
└── README.md                      # This file
```

## 贡献指南

1. **Fork the Repository and Clone Locally** - Create a personal fork on GitHub, then run `git clone https://github.com/your-username/tn-core.git` followed by `git remote add upstream https://github.com/techresources-navigator/tn-core.git`

2. **Create a Feature Branch with Descriptive Name** - Use pattern `feature/description` or `fix/issue-number`, for example `git checkout -b feature/support-ftp-protocol`

3. **Run Existing Tests Before Making Changes** - Execute `pytest tests/` from the root directory to ensure all 142 current tests pass; add new tests for any modified validator logic

4. **Update the Resource Index Documentation** - If adding new URL categories, modify `docs/user-manual/categories.md` and regenerate the markdown table using `python src/exporters/markdown.py --update-readme`

5. **Submit Pull Request with Detailed Change Log** - Include before/after examples, test results, and reference to any related issue using `Closes #` syntax in the description

## 常见问题

**Q: Why does the validator reject a URL that works perfectly in my browser?**  
A: The validator performs strict protocol adherence checks and disallows any URL missing a scheme (http:// or https://). It also rejects self-signed certificates by default unless you pass the `--insecure` flag during import. Some browsers silently correct malformed URLs like `www.example.com` to `http://www.example.com`, but this tool does not perform such automatic corrections to maintain data integrity.

**Q: How can I import more than 1000 URLs without hitting memory limits?**  
A: Use the streaming importer by adding the `--stream` flag: `python src/importer.py --input large-list.txt --stream --batch-size 200`. This processes URLs in chunks of 200, writes intermediate results to disk, and maintains constant memory usage around 50MB regardless of total input size.

**Q: Does the health checker follow HTTP redirects, and how many hops are allowed?**  
A: Yes, the health checker follows up to 5 redirects by default (configurable via `--max-redirects`). It distinguishes between temporary (302, 307) and permanent (301, 308) redirects, caching the final resolved URL for subsequent checks. Redirect loops are detected and terminated after 10 hops.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:37:38
