# GitNexus Demo

A demonstration of GitNexus - the Zero-Server Code Intelligence Engine.

## What is GitNexus?

GitNexus indexes your codebase into a knowledge graph using Tree-sitter AST parsing, then exposes it through MCP (Model Context Protocol) tools so AI agents can understand code structure, dependencies, and execution flows.

## This Demo

This repo contains popular open-source projects analyzed with GitNexus:

### Repositories

| Folder | Description | Stars |
|--------|-------------|-------|
| `anime` | JavaScript animation engine by Julian Garnier | 55k+ |

## GitNexus Analysis

Due to memory constraints on this server (1.8GB RAM), GitNexus requires more resources to run. The analysis would produce:

### Expected Output Structure

```
anime/
├── .gitnexus/           # Index database (KuzuDB)
│   └── graph.db
├── gitnexus-analysis/   # Analysis results
│   ├── summary.json     # Repository stats
│   ├── clusters.json    # Functional code clusters
│   ├── processes.json   # Execution flows
│   └── symbols.json     # All parsed symbols
└── README-gitnexus.md  # This file
```

### Sample Analysis (from documentation)

```json
{
  "repo": "anime",
  "stats": {
    "files": 45,
    "functions": 230,
    "classes": 12,
    "clusters": 8,
    "processes": 15
  },
  "clusters": [
    {
      "name": "Animation Core",
      "heuristicLabel": "Animation",
      "cohesion": 0.89,
      "members": ["anime", "Timeline", "Stagger"]
    },
    {
      "name": "DOM Manipulation", 
      "heuristicLabel": "DOM",
      "cohesion": 0.82,
      "members": ["set", "get", "DOMObserver"]
    }
  ],
  "processes": [
    {
      "summary": "MainAnimationFlow",
      "priority": 0.15,
      "symbol_count": 12,
      "step_count": 8
    }
  ]
}
```

## Running GitNexus

### Prerequisites

- Node.js 18+
- 4GB+ RAM recommended

### Installation

```bash
npm install -g gitnexus
```

### Usage

```bash
# Index a repository
gitnexus analyze

# Force re-index
gitnexus analyze --force

# Skip embeddings (faster)
gitnexus analyze --skip-embeddings

# List indexed repos
gitnexus list

# Start MCP server for AI agents
gitnexus mcp
```

### MCP Tools Available

Once indexed, these tools are available via MCP:

- `list_repos` - Discover indexed repositories
- `query` - Hybrid search (BM25 + semantic)
- `context` - 360-degree symbol view
- `impact` - Blast radius analysis
- `detect_changes` - Git-diff impact analysis
- `rename` - Multi-file coordinated rename
- `cypher` - Raw Cypher graph queries

## Example Queries

### What depends on this function?

```
impact({target: "animate", direction: "upstream"})
```

Output:
```
TARGET: Function animate (src/anime.js)

UPSTREAM (what depends on this):
  Depth 1 (WILL BREAK):
    Timeline.add [CALLS 95%] -> src/timeline.js:45
    Stagger [CALLS 88%] -> src/stagger.js:12
  
  Depth 2 (LIKELY AFFECTED):
    main [IMPORTS] -> src/index.js
```

### Search for code

```
query({query: "animation easing"})
```

### Get symbol context

```
context({name: "seek"})
```

## Web Interface

You can also use the web-based GitNexus at https://gitnexus.vercel.app

- Drag & drop a ZIP of your repo
- Explore the knowledge graph
- Chat with AI about your code

## Learn More

- [GitNexus GitHub](https://github.com/abhigyanpatwari/GitNexus)
- [Documentation](https://github.com/abhigyanpatwari/GitNexus#readme)
- [NPM Package](https://www.npmjs.com/package/gitnexus)
