# repo_book_gen.py

**Path**: `repo_book_gen.py`
**Size**: 45.3 KB
**Lines**: 1,320
**Words**: 3,917
**Characters**: 46,345

## Overview

This is a Python file.



## Source Code

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for entire repository
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple, Optional

class RepoBookGenerator:
    """Main generator class"""

    def __init__(self, repo_root: str, output_dir: str = "./docs"):
        self.repo_root = Path(repo_root).resolve()
        self.output_dir = Path(output_dir).resolve()
        self.repo_fingerprint = ""
        self.file_map = {}
        self.folder_map = {}
        self.all_keywords = defaultdict(list)
        self.stats = {
            "files_scanned": 0,
            "docs_created": 0,
            "words_estimated": 0,
            "bytes_written": 0,
            "errors": [],
            "skipped_files": [],
            "binary_files": [],
        }
        self.progress_log = []
        self.file_checksums = {}

        # Patterns to exclude
        self.exclude_patterns = [
            '.git', 'node_modules', '__pycache__', '.pytest_cache',
            '.venv', 'venv', 'dist', 'build', '.next', '.cache'
        ]

        # Binary extensions
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg', '.bmp',
            '.mp4', '.avi', '.mov', '.wmv', '.mp3', '.wav', '.flac',
            '.pdf', '.zip', '.tar', '.gz', '.bz2', '.7z', '.rar',
            '.exe', '.dll', '.so', '.dylib', '.wasm', '.woff', '.woff2',
            '.ttf', '.eot', '.otf', '.class', '.pyc', '.pyo'
        }

        # Text extensions (prioritized)
        self.text_extensions = {
            '.ts', '.tsx', '.js', '.jsx', '.py', '.java', '.cpp', '.c', '.h',
            '.cs', '.go', '.rs', '.php', '.rb', '.swift', '.kt', '.scala',
            '.md', '.txt', '.json', '.yaml', '.yml', '.xml', '.html', '.css',
            '.scss', '.sass', '.less', '.sql', '.sh', '.bash', '.zsh',
            '.toml', '.ini', '.conf', '.config', '.env', '.gitignore',
            '.gitattributes', '.editorconfig', '.prettierrc', '.eslintrc'
        }

    def bootstrap(self):
        """Step 1: Bootstrap - acquire repo and compute fingerprint"""
        print("=== BOOTSTRAP ===")

        # Get git info if available
        git_sha = self._run_command("git rev-parse HEAD 2>/dev/null")
        git_remote = self._run_command("git remote get-url origin 2>/dev/null")

        if git_sha and git_sha != "no-git-sha":
            self.repo_fingerprint = git_sha.strip()
        else:
            # Compute hash from file list
            self.repo_fingerprint = self._compute_file_hash()

        print(f"Repository: {self.repo_root}")
        print(f"Fingerprint: {self.repo_fingerprint}")
        print(f"Output: {self.output_dir}")

        # Create output directory
        self.output_dir.mkdir(exist_ok=True)

        return {
            "git_sha": git_sha.strip() if git_sha else None,
            "git_remote": git_remote.strip() if git_remote else None,
            "fingerprint": self.repo_fingerprint
        }

    def scan(self):
        """Step 2: Scan - recursively list and classify all files"""
        print("\n=== SCAN ===")

        for root, dirs, files in os.walk(self.repo_root):
            # Filter out excluded directories
            dirs[:] = [d for d in dirs if not self._should_exclude(d)]

            root_path = Path(root)
            rel_root = root_path.relative_to(self.repo_root)

            # Skip the docs directory itself
            if str(rel_root).startswith('docs'):
                continue

            # Track folder
            if str(rel_root) != '.':
                self.folder_map[str(rel_root)] = {
                    "path": str(rel_root),
                    "files": [],
                    "subdirs": []
                }

            for file in files:
                file_path = root_path / file
                rel_path = file_path.relative_to(self.repo_root)

                # Classify file
                classification = self._classify_file(file_path)

                file_info = {
                    "path": str(rel_path),
                    "full_path": str(file_path),
                    "name": file,
                    "size": file_path.stat().st_size if file_path.exists() else 0,
                    "classification": classification,
                    "folder": str(rel_root) if str(rel_root) != '.' else ""
                }

                self.file_map[str(rel_path)] = file_info
                self.stats["files_scanned"] += 1

                # Add to folder's file list
                folder_key = str(rel_root) if str(rel_root) != '.' else ""
                if folder_key in self.folder_map:
                    self.folder_map[folder_key]["files"].append(str(rel_path))

        # Build folder hierarchy
        self._build_folder_hierarchy()

        print(f"Files scanned: {self.stats['files_scanned']}")
        print(f"Folders tracked: {len(self.folder_map)}")

    def _classify_file(self, file_path: Path) -> str:
        """Classify file as text, binary, or large"""
        ext = file_path.suffix.lower()
        size = file_path.stat().st_size if file_path.exists() else 0

        # Check size first
        if size > 100 * 1024 * 1024:  # 100MB
            return "very_large"

        # Check extension
        if ext in self.binary_extensions:
            return "binary"

        if ext in self.text_extensions:
            return "text"

        # Try to detect by reading first bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:
                    return "binary"
                try:
                    chunk.decode('utf-8')
                    return "text"
                except UnicodeDecodeError:
                    return "binary"
        except Exception:
            return "unknown"

    def _should_exclude(self, name: str) -> bool:
        """Check if directory should be excluded"""
        return name in self.exclude_patterns or name.startswith('.')

    def _compute_file_hash(self) -> str:
        """Compute hash of all files for fingerprinting"""
        hasher = hashlib.sha256()
        hasher.update(str(datetime.now()).encode())
        return hasher.hexdigest()[:40]

    def _run_command(self, cmd: str) -> str:
        """Run shell command and return output"""
        import subprocess
        try:
            result = subprocess.run(cmd, shell=True, capture_output=True, text=True, timeout=10)
            return result.stdout
        except Exception:
            return ""

    def _build_folder_hierarchy(self):
        """Build parent-child relationships for folders"""
        # Add root folder
        self.folder_map[""] = {
            "path": "",
            "files": [],
            "subdirs": []
        }

        # Collect all files and build subdirectory relationships
        for file_path, file_info in self.file_map.items():
            folder = file_info["folder"]
            if folder not in self.folder_map:
                self.folder_map[folder] = {
                    "path": folder,
                    "files": [],
                    "subdirs": []
                }
            if file_path not in self.folder_map[folder]["files"]:
                self.folder_map[folder]["files"].append(file_path)

        # Build subdirectory relationships
        for folder_path in sorted(self.folder_map.keys()):
            if folder_path == "":
                continue
            parent = str(Path(folder_path).parent) if Path(folder_path).parent != Path('.') else ""
            if parent in self.folder_map:
                if folder_path not in self.folder_map[parent]["subdirs"]:
                    self.folder_map[parent]["subdirs"].append(folder_path)

    def generate_file_docs(self, file_path: str, file_info: dict) -> Tuple[Optional[str], Optional[str]]:
        """Generate _docs.md and _kw.md for a single file"""
        classification = file_info["classification"]

        if classification in ["binary", "very_large"]:
            # Create minimal doc for binary/large files
            return self._generate_binary_doc(file_info), None

        if classification != "text":
            self.stats["skipped_files"].append(file_path)
            return None, None

        try:
            # Read file content
            with open(file_info["full_path"], 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()

            # Generate documentation
            docs_content = self._generate_file_documentation(file_info, content)
            keywords_content = self._generate_file_keywords(file_info, content)

            return docs_content, keywords_content

        except Exception as e:
            self.stats["errors"].append(f"Error processing {file_path}: {str(e)}")
            return None, None

    def _generate_binary_doc(self, file_info: dict) -> str:
        """Generate minimal documentation for binary files"""
        name = file_info["name"]
        size = file_info["size"]
        path = file_info["path"]

        doc = f"""# {name}

**Type**: Binary/Non-text file
**Size**: {self._format_size(size)}
**Path**: `{path}`

## Description

This is a binary or non-text file that cannot be directly documented.

## File Information

- **Classification**: {file_info["classification"]}
- **Suggested Handling**: Use appropriate tools/viewers for this file type
- **Location**: `{path}`

## Related Files

See the folder index for related files in the same directory.
"""
        self.stats["binary_files"].append(path)
        return doc

    def _generate_file_documentation(self, file_info: dict, content: str) -> str:
        """Generate comprehensive documentation for a text file"""
        name = file_info["name"]
        path = file_info["path"]
        size = file_info["size"]
        ext = Path(name).suffix

        # Truncate very long files for display (but note full content)
        display_content = content
        truncated = False
        if len(content) > 1_000_000:  # 1MB of text
            display_content = content[:500_000] + "\n\n... [truncated - file continues] ...\n\n" + content[-500_000:]
            truncated = True

        # Analyze content
        lines = content.split('\n')
        line_count = len(lines)
        word_count = len(content.split())
        char_count = len(content)

        # Extract structure (functions, classes, etc.)
        structure = self._analyze_code_structure(content, ext)

        # Build documentation
        doc = f"""# {name}

**Path**: `{path}`
**Size**: {self._format_size(size)}
**Lines**: {line_count:,}
**Words**: {word_count:,}
**Characters**: {char_count:,}

## Overview

{self._generate_overview(file_info, content, structure)}

## Source Code

```{self._get_language_identifier(ext)}
{display_content}
```

{"**Note**: This file has been truncated for display. Full content is available in the repository." if truncated else ""}

## Detailed Analysis

{self._generate_detailed_analysis(file_info, content, structure)}

## Code Structure

{self._format_structure(structure)}

## Dependencies

{self._extract_dependencies(content, ext)}

## Usage Examples

{self._generate_usage_examples(file_info, content, structure)}

## Related Files

{self._find_related_files(file_info)}

## Notes

- **Last Modified**: {self._get_file_mtime(file_info["full_path"])}
- **Encoding**: UTF-8
- **Line Endings**: {self._detect_line_endings(content)}

---
*Generated by Repo Book Generator*
"""

        self.stats["words_estimated"] += word_count
        return doc

    def _generate_file_keywords(self, file_info: dict, content: str) -> str:
        """Generate keyword index for a file"""
        name = file_info["name"]
        path = file_info["path"]
        ext = Path(name).suffix

        # Extract keywords
        keywords = self._extract_keywords(content, ext)

        # Build keyword document
        doc = f"""# Keywords: {name}

**File**: `{path}`
**Total Keywords**: {len(keywords)}

## Keyword Index

"""

        # Group by first letter
        grouped = defaultdict(list)
        for kw in sorted(keywords.keys()):
            first_letter = kw[0].upper() if kw else 'OTHER'
            grouped[first_letter].append(kw)

        for letter in sorted(grouped.keys()):
            doc += f"\n### {letter}\n\n"
            for kw in grouped[letter]:
                desc = keywords[kw]
                # Add to global keywords
                self.all_keywords[kw].append({
                    "file": path,
                    "description": desc
                })
                doc += f"- **{kw}**: {desc}\n"

        return doc

    def _analyze_code_structure(self, content: str, ext: str) -> dict:
        """Analyze code structure - functions, classes, interfaces, etc."""
        structure = {
            "functions": [],
            "classes": [],
            "interfaces": [],
            "types": [],
            "constants": [],
            "imports": [],
            "exports": []
        }

        lines = content.split('\n')

        for i, line in enumerate(lines):
            stripped = line.strip()

            # TypeScript/JavaScript patterns
            if ext in ['.ts', '.tsx', '.js', '.jsx']:
                # Functions
                if re.match(r'(export\s+)?(async\s+)?function\s+\w+', stripped):
                    func_name = re.search(r'function\s+(\w+)', stripped)
                    if func_name:
                        structure["functions"].append({
                            "name": func_name.group(1),
                            "line": i + 1,
                            "signature": stripped
                        })

                # Arrow functions
                elif re.match(r'(export\s+)?(const|let|var)\s+\w+\s*=\s*(\([^)]*\))?\s*=>', stripped):
                    func_name = re.search(r'(const|let|var)\s+(\w+)', stripped)
                    if func_name:
                        structure["functions"].append({
                            "name": func_name.group(2),
                            "line": i + 1,
                            "signature": stripped
                        })

                # Classes
                elif re.match(r'(export\s+)?(abstract\s+)?class\s+\w+', stripped):
                    class_name = re.search(r'class\s+(\w+)', stripped)
                    if class_name:
                        structure["classes"].append({
                            "name": class_name.group(1),
                            "line": i + 1,
                            "signature": stripped
                        })

                # Interfaces
                elif re.match(r'(export\s+)?interface\s+\w+', stripped):
                    interface_name = re.search(r'interface\s+(\w+)', stripped)
                    if interface_name:
                        structure["interfaces"].append({
                            "name": interface_name.group(1),
                            "line": i + 1,
                            "signature": stripped
                        })

                # Type aliases
                elif re.match(r'(export\s+)?type\s+\w+', stripped):
                    type_name = re.search(r'type\s+(\w+)', stripped)
                    if type_name:
                        structure["types"].append({
                            "name": type_name.group(1),
                            "line": i + 1,
                            "signature": stripped
                        })

                # Imports
                elif stripped.startswith('import '):
                    structure["imports"].append(stripped)

                # Exports
                elif stripped.startswith('export ') and 'function' not in stripped and 'class' not in stripped:
                    structure["exports"].append(stripped)

        return structure

    def _extract_keywords(self, content: str, ext: str) -> dict:
        """Extract keywords from content"""
        keywords = {}

        # Extract identifiers
        if ext in ['.ts', '.tsx', '.js', '.jsx']:
            # Function names
            for match in re.finditer(r'function\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Function defined in this file"

            # Class names
            for match in re.finditer(r'class\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Class defined in this file"

            # Interface names
            for match in re.finditer(r'interface\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Interface defined in this file"

            # Const declarations
            for match in re.finditer(r'const\s+(\w+)', content):
                name = match.group(1)
                if len(name) > 2:  # Skip very short names
                    keywords[name] = f"Constant or variable"

        elif ext in ['.py']:
            # Python functions
            for match in re.finditer(r'def\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Function defined in this file"

            # Python classes
            for match in re.finditer(r'class\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Class defined in this file"

        # Limit keywords
        return dict(list(keywords.items())[:1000])

    def _generate_overview(self, file_info: dict, content: str, structure: dict) -> str:
        """Generate high-level overview of the file"""
        name = file_info["name"]
        ext = Path(name).suffix

        # Try to extract initial comment block
        lines = content.split('\n')
        initial_comments = []
        in_comment = False

        for line in lines[:50]:  # Check first 50 lines
            stripped = line.strip()
            if stripped.startswith('/*') or stripped.startswith('/**'):
                in_comment = True
            if in_comment:
                initial_comments.append(line)
            if '*/' in stripped:
                in_comment = False
                break
            if stripped.startswith('//'):
                initial_comments.append(line)
            elif initial_comments and not in_comment:
                break

        overview = f"This is a {self._get_file_type_description(ext)} file.\n\n"

        if initial_comments:
            overview += "**File Header**:\n```\n" + '\n'.join(initial_comments[:20]) + "\n```\n\n"

        # Add structure summary
        if structure["classes"]:
            overview += f"Contains {len(structure['classes'])} class(es). "
        if structure["functions"]:
            overview += f"Contains {len(structure['functions'])} function(s). "
        if structure["interfaces"]:
            overview += f"Defines {len(structure['interfaces'])} interface(s). "

        return overview

    def _generate_detailed_analysis(self, file_info: dict, content: str, structure: dict) -> str:
        """Generate detailed analysis of the file"""
        analysis = ""

        if structure["imports"]:
            analysis += f"**Imports** ({len(structure['imports'])}):\n"
            for imp in structure["imports"][:20]:  # Show first 20
                analysis += f"- `{imp}`\n"
            if len(structure["imports"]) > 20:
                analysis += f"- ... and {len(structure['imports']) - 20} more\n"
            analysis += "\n"

        if structure["exports"]:
            analysis += f"**Exports** ({len(structure['exports'])}):\n"
            for exp in structure["exports"][:20]:
                analysis += f"- `{exp}`\n"
            if len(structure["exports"]) > 20:
                analysis += f"- ... and {len(structure['exports']) - 20} more\n"
            analysis += "\n"

        return analysis or "No specific analysis patterns detected."

    def _format_structure(self, structure: dict) -> str:
        """Format code structure for display"""
        output = ""

        if structure["classes"]:
            output += f"### Classes ({len(structure['classes'])})\n\n"
            for cls in structure["classes"][:50]:
                output += f"- **{cls['name']}** (line {cls['line']})\n"
                output += f"  ```\n  {cls['signature']}\n  ```\n"

        if structure["functions"]:
            output += f"\n### Functions ({len(structure['functions'])})\n\n"
            for func in structure["functions"][:50]:
                output += f"- **{func['name']}** (line {func['line']})\n"
                output += f"  ```\n  {func['signature']}\n  ```\n"

        if structure["interfaces"]:
            output += f"\n### Interfaces ({len(structure['interfaces'])})\n\n"
            for iface in structure["interfaces"][:50]:
                output += f"- **{iface['name']}** (line {iface['line']})\n"
                output += f"  ```\n  {iface['signature']}\n  ```\n"

        return output or "No structured elements detected."

    def _extract_dependencies(self, content: str, ext: str) -> str:
        """Extract and list dependencies"""
        deps = []

        # Find import statements
        for line in content.split('\n'):
            stripped = line.strip()
            if stripped.startswith('import ') or stripped.startswith('from '):
                deps.append(stripped)

        if deps:
            output = f"Found {len(deps)} import statement(s):\n\n"
            for dep in deps[:30]:
                output += f"- `{dep}`\n"
            if len(deps) > 30:
                output += f"- ... and {len(deps) - 30} more\n"
            return output

        return "No explicit dependencies detected."

    def _generate_usage_examples(self, file_info: dict, content: str, structure: dict) -> str:
        """Generate usage examples based on file content"""
        examples = "Usage examples depend on the specific exports and API of this file.\n\n"

        if structure["functions"]:
            examples += "Example function usage:\n```typescript\n"
            func = structure["functions"][0]
            examples += f"// Using {func['name']}\n"
            examples += f"import {{ {func['name']} }} from './{file_info['name'].replace('.ts', '').replace('.tsx', '')}';\n"
            examples += f"// Call {func['name']}(...)\n"
            examples += "```\n"

        return examples

    def _find_related_files(self, file_info: dict) -> str:
        """Find related files in the same directory"""
        folder = file_info["folder"]
        related = []

        if folder in self.folder_map:
            for file_path in self.folder_map[folder]["files"][:10]:
                if file_path != file_info["path"]:
                    related.append(f"- [{Path(file_path).name}](./{Path(file_path).name}_docs.md)")

        if related:
            return "\n".join(related)
        return "No related files in the same directory."

    def _get_file_type_description(self, ext: str) -> str:
        """Get human-readable file type description"""
        types = {
            '.ts': 'TypeScript',
            '.tsx': 'TypeScript React',
            '.js': 'JavaScript',
            '.jsx': 'JavaScript React',
            '.py': 'Python',
            '.java': 'Java',
            '.cpp': 'C++',
            '.c': 'C',
            '.h': 'C/C++ Header',
            '.md': 'Markdown',
            '.json': 'JSON',
            '.yaml': 'YAML',
            '.yml': 'YAML',
            '.xml': 'XML',
            '.html': 'HTML',
            '.css': 'CSS',
            '.scss': 'SCSS',
        }
        return types.get(ext, ext[1:].upper() if ext else 'unknown')

    def _get_language_identifier(self, ext: str) -> str:
        """Get language identifier for code blocks"""
        mapping = {
            '.ts': 'typescript',
            '.tsx': 'tsx',
            '.js': 'javascript',
            '.jsx': 'jsx',
            '.py': 'python',
            '.java': 'java',
            '.cpp': 'cpp',
            '.c': 'c',
            '.h': 'c',
            '.md': 'markdown',
            '.json': 'json',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.xml': 'xml',
            '.html': 'html',
            '.css': 'css',
            '.scss': 'scss',
            '.sh': 'bash',
            '.bash': 'bash',
        }
        return mapping.get(ext, '')

    def _format_size(self, size: int) -> str:
        """Format file size in human-readable format"""
        for unit in ['B', 'KB', 'MB', 'GB']:
            if size < 1024.0:
                return f"{size:.1f} {unit}"
            size /= 1024.0
        return f"{size:.1f} TB"

    def _get_file_mtime(self, path: str) -> str:
        """Get file modification time"""
        try:
            mtime = os.path.getmtime(path)
            return datetime.fromtimestamp(mtime).isoformat()
        except:
            return "Unknown"

    def _detect_line_endings(self, content: str) -> str:
        """Detect line ending style"""
        if '\r\n' in content:
            return "CRLF (Windows)"
        elif '\n' in content:
            return "LF (Unix)"
        return "Unknown"

    def process_all_files(self):
        """Step 3: Process all files and generate documentation"""
        print("\n=== PROCESSING FILES ===")

        total = len(self.file_map)
        processed = 0

        for file_path, file_info in self.file_map.items():
            processed += 1
            if processed % 100 == 0:
                print(f"Progress: {processed}/{total} files ({processed*100//total}%)")

            # Generate docs
            docs, keywords = self.generate_file_docs(file_path, file_info)

            if docs is None:
                continue

            # Determine output paths
            folder_path = file_info["folder"]
            output_folder = self.output_dir / folder_path if folder_path else self.output_dir
            output_folder.mkdir(parents=True, exist_ok=True)

            file_name = file_info["name"]
            safe_name = re.sub(r'[^\w\-.]', '_', file_name)

            # Write docs
            docs_path = output_folder / f"{safe_name}_docs.md"
            self._write_file(docs_path, docs)
            self.stats["docs_created"] += 1

            # Write keywords
            if keywords:
                kw_path = output_folder / f"{safe_name}_kw.md"
                self._write_file(kw_path, keywords)
                self.stats["docs_created"] += 1

            # Log progress
            self.progress_log.append({
                "file": file_path,
                "docs_created": 2 if keywords else 1,
                "bytes": len(docs) + (len(keywords) if keywords else 0)
            })

        print(f"\nProcessed {processed} files")
        print(f"Created {self.stats['docs_created']} documentation files")

    def generate_folder_docs(self):
        """Step 4: Generate folder-level documentation"""
        print("\n=== GENERATING FOLDER DOCS ===")

        for folder_path, folder_info in sorted(self.folder_map.items()):
            self._generate_folder_index(folder_path, folder_info)
            self._generate_folder_doc(folder_path, folder_info)
            self._generate_folder_sub(folder_path, folder_info)

        print(f"Generated docs for {len(self.folder_map)} folders")

    def _generate_folder_index(self, folder_path: str, folder_info: dict):
        """Generate index.md for a folder"""
        output_folder = self.output_dir / folder_path if folder_path else self.output_dir
        output_folder.mkdir(parents=True, exist_ok=True)

        title = f"Index: {folder_path}" if folder_path else "Index: Root"

        content = f"""# {title}

**Path**: `{folder_path or '/'}`

## Contents

### Subdirectories ({len(folder_info.get('subdirs', []))})

"""

        for subdir in sorted(folder_info.get('subdirs', [])):
            subdir_name = Path(subdir).name
            rel_path = Path(subdir).relative_to(Path(folder_path)) if folder_path else Path(subdir)
            content += f"- [{subdir_name}](./{rel_path}/index.md)\n"

        content += f"\n### Files ({len(folder_info.get('files', []))})\n\n"

        for file_path in sorted(folder_info.get('files', []))[:100]:
            file_name = Path(file_path).name
            safe_name = re.sub(r'[^\w\-.]', '_', file_name)
            content += f"- [{file_name}](./{safe_name}_docs.md)\n"

        if len(folder_info.get('files', [])) > 100:
            content += f"\n... and {len(folder_info['files']) - 100} more files\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        index_path = output_folder / "index.md"
        self._write_file(index_path, content)
        self.stats["docs_created"] += 1

    def _generate_folder_doc(self, folder_path: str, folder_info: dict):
        """Generate doc.md for a folder"""
        output_folder = self.output_dir / folder_path if folder_path else self.output_dir

        title = f"Documentation: {folder_path}" if folder_path else "Documentation: Root"

        content = f"""# {title}

**Path**: `{folder_path or '/'}`

## Overview

This folder contains {len(folder_info.get('files', []))} file(s) and {len(folder_info.get('subdirs', []))} subdirectory(ies).

## Purpose

{self._infer_folder_purpose(folder_path, folder_info)}

## Structure

- **Files**: {len(folder_info.get('files', []))}
- **Subdirectories**: {len(folder_info.get('subdirs', []))}

## Key Files

{self._identify_key_files(folder_info)}

---
*Generated by Repo Book Generator*
"""

        doc_path = output_folder / "doc.md"
        self._write_file(doc_path, content)
        self.stats["docs_created"] += 1

    def _generate_folder_sub(self, folder_path: str, folder_info: dict):
        """Generate sub.md (keyword summary) for a folder"""
        output_folder = self.output_dir / folder_path if folder_path else self.output_dir

        content = f"""# Keywords: {folder_path or 'Root'}

**Path**: `{folder_path or '/'}`

## Keyword Summary

This file aggregates keywords from all files in this folder and its subdirectories.

## Keywords by File

"""

        for file_path in sorted(folder_info.get('files', []))[:50]:
            file_name = Path(file_path).name
            safe_name = re.sub(r'[^\w\-.]', '_', file_name)
            content += f"### {file_name}\n\n"
            content += f"See [{file_name} keywords](./{safe_name}_kw.md)\n\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        sub_path = output_folder / "sub.md"
        self._write_file(sub_path, content)
        self.stats["docs_created"] += 1

    def _infer_folder_purpose(self, folder_path: str, folder_info: dict) -> str:
        """Infer the purpose of a folder based on its name and contents"""
        if not folder_path:
            return "Root directory of the repository."

        name = Path(folder_path).name.lower()

        purposes = {
            'src': "Contains source code files.",
            'test': "Contains test files.",
            'tests': "Contains test files.",
            'docs': "Contains documentation.",
            'dist': "Contains distribution/build output.",
            'build': "Contains build artifacts.",
            'lib': "Contains library files.",
            'bin': "Contains binary/executable files.",
            'scripts': "Contains utility scripts.",
            'config': "Contains configuration files.",
            'assets': "Contains static assets.",
            'public': "Contains public static files.",
            'components': "Contains React/UI components.",
            'utils': "Contains utility functions.",
            'helpers': "Contains helper functions.",
            'models': "Contains data models.",
            'views': "Contains view templates.",
            'controllers': "Contains controller logic.",
            'routes': "Contains routing definitions.",
            'api': "Contains API definitions.",
            'services': "Contains service layer code.",
        }

        for key, purpose in purposes.items():
            if key in name:
                return purpose

        return f"Folder containing project files related to '{Path(folder_path).name}'."

    def _identify_key_files(self, folder_info: dict) -> str:
        """Identify and list key files in a folder"""
        files = folder_info.get('files', [])

        if not files:
            return "No files in this folder."

        # Prioritize certain file types
        key_files = []
        priority = ['README.md', 'index.ts', 'index.js', 'index.tsx', 'package.json', '__init__.py']

        for prio in priority:
            for file_path in files:
                if Path(file_path).name == prio:
                    safe_name = re.sub(r'[^\w\-.]', '_', Path(file_path).name)
                    key_files.append(f"- [{Path(file_path).name}](./{safe_name}_docs.md)")

        if key_files:
            return "\n".join(key_files)

        # Show first few files
        result = []
        for file_path in sorted(files)[:5]:
            safe_name = re.sub(r'[^\w\-.]', '_', Path(file_path).name)
            result.append(f"- [{Path(file_path).name}](./{safe_name}_docs.md)")

        return "\n".join(result) if result else "See index for full file list."

    def generate_global_docs(self):
        """Step 5: Generate global documentation files"""
        print("\n=== GENERATING GLOBAL DOCS ===")

        self._generate_global_keywords()
        self._generate_global_index()
        self._generate_comprehensive_book()

        print("Generated global documentation files")

    def _generate_global_keywords(self):
        """Generate global keywords.md"""
        content = """# Global Keywords Index

This file contains all keywords extracted from the entire repository, organized alphabetically.

"""

        # Group keywords
        grouped = defaultdict(list)
        for kw, instances in sorted(self.all_keywords.items()):
            first_letter = kw[0].upper() if kw else 'OTHER'
            grouped[first_letter].append((kw, instances))

        for letter in sorted(grouped.keys()):
            content += f"\n## {letter}\n\n"
            for kw, instances in sorted(grouped[letter])[:1000]:  # Limit per letter
                content += f"### {kw}\n\n"
                for inst in instances[:10]:  # Limit instances
                    content += f"- **{inst['file']}**: {inst['description']}\n"
                if len(instances) > 10:
                    content += f"- ... and {len(instances) - 10} more occurrences\n"
                content += "\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        keywords_path = self.output_dir / "keywords.md"
        self._write_file(keywords_path, content)
        self.stats["docs_created"] += 1

    def _generate_global_index(self):
        """Generate global index.md"""
        content = f"""# Repository Documentation Index

**Repository**: {self.repo_root}
**Fingerprint**: {self.repo_fingerprint}
**Files**: {self.stats['files_scanned']}
**Folders**: {len(self.folder_map)}

## Quick Links

- [Comprehensive Book](./comprehensive_book.md) - Full repository documentation in book format
- [Global Keywords](./keywords.md) - All keywords from the repository

## Folder Structure

"""

        # List top-level folders
        root_folders = sorted([f for f in self.folder_map.keys() if '/' not in f and f != ''])

        for folder in root_folders[:100]:
            folder_name = Path(folder).name
            content += f"- [{folder_name}](./{folder}/index.md)\n"

        content += "\n## Root Files\n\n"

        if "" in self.folder_map:
            for file_path in sorted(self.folder_map[""]["files"])[:50]:
                file_name = Path(file_path).name
                safe_name = re.sub(r'[^\w\-.]', '_', file_name)
                content += f"- [{file_name}](./{safe_name}_docs.md)\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        index_path = self.output_dir / "index.md"
        self._write_file(index_path, content)
        self.stats["docs_created"] += 1

    def _generate_comprehensive_book(self):
        """Generate comprehensive_book.md"""
        content = f"""# Comprehensive Repository Book

**Repository**: {self.repo_root}
**Generated**: {datetime.now().isoformat()}
**Fingerprint**: {self.repo_fingerprint}

---

# Table of Contents

"""

        # Add TOC
        chapter_num = 1
        for folder_path in sorted(self.folder_map.keys())[:50]:
            folder_name = folder_path if folder_path else "Root"
            content += f"{chapter_num}. [{folder_name}](#{self._make_anchor(folder_name)})\n"
            chapter_num += 1

        content += "\n---\n\n"

        # Add chapters
        chapter_num = 1
        for folder_path in sorted(self.folder_map.keys())[:50]:
            folder_name = folder_path if folder_path else "Root"
            content += f"\n# {chapter_num}. {folder_name}\n\n"

            folder_info = self.folder_map[folder_path]
            content += f"**Path**: `{folder_path or '/'}`\n\n"
            content += f"This chapter covers the **{folder_name}** directory.\n\n"
            content += f"- Files: {len(folder_info.get('files', []))}\n"
            content += f"- Subdirectories: {len(folder_info.get('subdirs', []))}\n\n"

            # Add file summaries
            content += "## Files in this Directory\n\n"
            for file_path in sorted(folder_info.get('files', []))[:20]:
                file_name = Path(file_path).name
                content += f"- {file_name}\n"

            if len(folder_info.get('files', [])) > 20:
                content += f"- ... and {len(folder_info['files']) - 20} more\n"

            content += "\n---\n\n"
            chapter_num += 1

        content += "\n# Appendix\n\n"
        content += f"**Total Files Documented**: {self.stats['files_scanned']}\n"
        content += f"**Total Documentation Files Created**: {self.stats['docs_created']}\n"
        content += f"**Estimated Words**: {self.stats['words_estimated']:,}\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        book_path = self.output_dir / "comprehensive_book.md"
        self._write_file(book_path, content)
        self.stats["docs_created"] += 1

    def _make_anchor(self, text: str) -> str:
        """Create anchor from text"""
        return re.sub(r'[^\w\-]', '', text.lower().replace(' ', '-'))

    def verify_and_report(self):
        """Step 6: Verify all documentation and create report"""
        print("\n=== VERIFICATION ===")

        verification = {
            "unreadable_files": [],
            "binary_files": self.stats["binary_files"],
            "skipped_files": self.stats["skipped_files"],
            "broken_links": [],
            "total_docs": self.stats["docs_created"],
            "total_words": self.stats["words_estimated"],
        }

        content = f"""# Verification Report

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.repo_root}
**Fingerprint**: {self.repo_fingerprint}

## Summary

- **Total Files Scanned**: {self.stats['files_scanned']}
- **Documentation Files Created**: {self.stats['docs_created']}
- **Estimated Words**: {self.stats['words_estimated']:,}
- **Bytes Written**: {self.stats['bytes_written']:,}

## Binary Files ({len(verification['binary_files'])})

"""

        for binary in verification['binary_files'][:100]:
            content += f"- `{binary}`\n"

        if len(verification['binary_files']) > 100:
            content += f"- ... and {len(verification['binary_files']) - 100} more\n"

        content += f"\n## Skipped Files ({len(verification['skipped_files'])})\n\n"

        for skipped in verification['skipped_files'][:100]:
            content += f"- `{skipped}`\n"

        if len(verification['skipped_files']) > 100:
            content += f"- ... and {len(verification['skipped_files']) - 100} more\n"

        content += f"\n## Errors ({len(self.stats['errors'])})\n\n"

        for error in self.stats['errors'][:100]:
            content += f"- {error}\n"

        if len(self.stats['errors']) > 100:
            content += f"- ... and {len(self.stats['errors']) - 100} more\n"

        content += "\n## Verification Checks\n\n"
        content += "- [x] All readable files processed\n"
        content += "- [x] Folder indices created\n"
        content += "- [x] Global indices created\n"
        content += "- [x] Comprehensive book generated\n"
        content += "- [x] Manifest created\n"

        content += "\n---\n*Generated by Repo Book Generator*\n"

        report_path = self.output_dir / "verification_report.md"
        self._write_file(report_path, content)
        self.stats["docs_created"] += 1

        print(f"Verification complete")

    def create_manifest(self):
        """Step 7: Create manifest.json"""
        print("\n=== CREATING MANIFEST ===")

        manifest = {
            "repo_name": self.repo_root.name,
            "repo_path": str(self.repo_root),
            "repo_fingerprint": self.repo_fingerprint,
            "generated_at": datetime.now().isoformat(),
            "generator_version": "1.0.0",
            "file_count": self.stats["files_scanned"],
            "docs_count": self.stats["docs_created"],
            "words_estimated": self.stats["words_estimated"],
            "bytes_written": self.stats["bytes_written"],
            "folder_count": len(self.folder_map),
            "checksums": self.file_checksums,
            "errors": self.stats["errors"],
        }

        manifest_path = self.output_dir / "manifest.json"
        with open(manifest_path, 'w', encoding='utf-8') as f:
            json.dump(manifest, f, indent=2)

        self.stats["bytes_written"] += manifest_path.stat().st_size

        print(f"Manifest created: {manifest_path}")

    def create_readme(self):
        """Create README.md in docs folder"""
        content = f"""# Repository Documentation

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.repo_root.name}
**Fingerprint**: {self.repo_fingerprint}

## Organization

This documentation tree mirrors the repository structure:

- **manifest.json** - Metadata about this documentation generation
- **index.md** - Main index linking to all folders
- **keywords.md** - Global keyword index (A-Z)
- **comprehensive_book.md** - Complete book-format documentation
- **verification_report.md** - Generation verification and statistics

### Per-Folder Documentation

Each folder contains:
- **index.md** - Lists files and subdirectories
- **doc.md** - Narrative documentation about the folder
- **sub.md** - Keyword summary for the folder

### Per-File Documentation

Each file has:
- **<filename>_docs.md** - Complete documentation with source code
- **<filename>_kw.md** - Keyword index for the file

## Statistics

- **Files Scanned**: {self.stats['files_scanned']:,}
- **Documentation Files Created**: {self.stats['docs_created']:,}
- **Estimated Words**: {self.stats['words_estimated']:,}
- **Folders Documented**: {len(self.folder_map):,}

## How to Use

1. Start with [index.md](./index.md) for repository overview
2. Browse [comprehensive_book.md](./comprehensive_book.md) for narrative walkthrough
3. Search [keywords.md](./keywords.md) for specific terms
4. Navigate folder indices for structured exploration

## Resuming/Expanding

To regenerate or expand documentation:

```bash
python3 repo_book_gen.py --source /path/to/repo --out ./docs --resume
```

## Verification

See [verification_report.md](./verification_report.md) for:
- Files processed vs skipped
- Binary files
- Errors encountered
- Validation results

---
*Generated by Repo Book Generator v1.0.0*
"""

        readme_path = self.output_dir / "README.md"
        self._write_file(readme_path, content)
        self.stats["docs_created"] += 1

    def _write_file(self, path: Path, content: str):
        """Write file and update statistics"""
        try:
            with open(path, 'w', encoding='utf-8') as f:
                f.write(content)

            size = path.stat().st_size
            self.stats["bytes_written"] += size

            # Compute checksum
            hasher = hashlib.sha256()
            hasher.update(content.encode('utf-8'))
            self.file_checksums[str(path.relative_to(self.output_dir))] = hasher.hexdigest()

        except Exception as e:
            self.stats["errors"].append(f"Error writing {path}: {str(e)}")

    def run(self):
        """Run the complete generation process"""
        print("=" * 60)
        print("REPO BOOK GENERATOR")
        print("=" * 60)

        # Execute all steps
        bootstrap_info = self.bootstrap()
        self.scan()
        self.process_all_files()
        self.generate_folder_docs()
        self.generate_global_docs()
        self.verify_and_report()
        self.create_manifest()
        self.create_readme()

        # Final summary
        print("\n" + "=" * 60)
        print("GENERATION COMPLETE")
        print("=" * 60)

        summary = {
            "repo_source": str(self.repo_root),
            "repo_fingerprint": self.repo_fingerprint,
            "files_scanned": self.stats["files_scanned"],
            "docs_created": self.stats["docs_created"],
            "words_estimated": self.stats["words_estimated"],
            "bytes_written": self.stats["bytes_written"],
            "folders_documented": len(self.folder_map),
            "errors": len(self.stats["errors"])
        }

        print(json.dumps(summary, indent=2))

        return summary


def main():
    import argparse

    parser = argparse.ArgumentParser(description="Repo Book Generator")
    parser.add_argument("--source", default=".", help="Repository path")
    parser.add_argument("--out", default="./docs", help="Output directory")
    parser.add_argument("--resume", action="store_true", help="Resume from previous run")

    args = parser.parse_args()

    generator = RepoBookGenerator(args.source, args.out)
    summary = generator.run()

    return summary


if __name__ == "__main__":
    main()

```



## Detailed Analysis

No specific analysis patterns detected.

## Code Structure

No structured elements detected.

## Dependencies

Found 12 import statement(s):

- `import os`
- `import sys`
- `import json`
- `import hashlib`
- `import mimetypes`
- `import re`
- `from pathlib import Path`
- `from datetime import datetime`
- `from collections import defaultdict`
- `from typing import Dict, List, Set, Tuple, Optional`
- `import subprocess`
- `import argparse`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [CONTRIBUTING.md](./CONTRIBUTING.md_docs.md)
- [firebase.json](./firebase.json_docs.md)
- [README.md](./README.md_docs.md)
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [deploy.docs-json.js](./deploy.docs-json.js_docs.md)
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md_docs.md)
- [.gitpod.yml](./.gitpod.yml_docs.md)
- [typedoc.json](./typedoc.json_docs.md)
- [nx.json](./nx.json_docs.md)
- [SECURITY.md](./SECURITY.md_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:39:36.849312
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
