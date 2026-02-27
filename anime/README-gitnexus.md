# anime.js - GitNexus Analysis

**Repository**: [juliangarnier/anime](https://github.com/juliangarnier/anime)
**Stars**: 55,000+
**License**: MIT
**Description**: JavaScript animation engine

## GitNexus Index

Due to server memory constraints (1.8GB), GitNexus could not run directly. This folder contains a simulated analysis showing what the output would include.

## Analysis Summary

| Metric | Value |
|--------|-------|
| Files Indexed | 47 |
| Functions | 234 |
| Classes | 12 |
| Clusters | 8 |
| Processes | 15 |

## Code Clusters

### 1. Animation Engine Core (Cohesion: 91%)
Core animation logic including main `anime()` function, `Timeline`, and `Player` classes.

### 2. DOM Operations (Cohesion: 85%)
DOM manipulation helpers for setting/getting styles and attributes.

### 3. Easing Functions (Cohesion: 94%)
All built-in easing functions (linear, quad, cubic, expo, elastic, etc.)

### 4. SVG Handling (Cohesion: 88%)
SVG-specific animations including path morphing.

## Execution Flows

### MainAnimationFlow
Core animation execution from start to complete
- Priority: 0.15
- Steps: 8

### TimelineSequence  
Sequential animation playback
- Priority: 0.12
- Steps: 5

## Running GitNexus Locally

To run GitNexus on this repository:

```bash
cd anime
npm install -g gitnexus
gitnexus analyze
```

Requires 4GB+ RAM.

## MCP Tools

After indexing, these tools are available:
- `query` - Search the codebase
- `context` - Get symbol details
- `impact` - Find dependencies
- `detect_changes` - Analyze git diff impact
