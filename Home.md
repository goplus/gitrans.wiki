# gitrans - Git Transform

A tool for maintaining downstream forks by applying automated patches to upstream versions, eliminating the need to directly modify upstream code.

## Overview

gitrans enables you to maintain a clean separation between upstream code and your customizations. Instead of making direct modifications that lead to merge conflicts, you define transformation scripts that automatically generate your version from any upstream commit.

**Formula:** `UpstreamCommit + PatchScript => OurCommit`

## Key Concepts

- **Upstream**: The original repository you're forking from
- **Target Branch**: The branch tracking upstream (usually `main`)
- **Working Branch**: Your customized branch (e.g., `foo`) where patches are applied
- **PatchScript**: Transformation script `git_patch.gox` written in XGo
- **Generated Commit**: Your customized version on the working branch

## Benefits

- **Conflict-Free Updates**: Easily upgrade to new upstream versions without merge conflicts
- **Reproducible Builds**: Your customizations are codified as scripts, not ad-hoc commits
- **Clear Separation**: Upstream code remains untouched; all changes are declarative
- **Version Control for Patches**: Track your customization logic separately from the generated code
- **Simple Workflow**: Works naturally with GitHub's fork workflow

## Installation

Install XGo (if not already installed):

```bash
go install github.com/goplus/gox/xgo@latest
```

No separate installation of gitrans is needed - you'll run it directly using `xgo run .`

## Recommended Workflow

### Step 1: Fork the Upstream Repository

Fork the upstream repository on GitHub (or your Git hosting platform).

```
upstream/repo (original repository)
    ↓ fork
yourusername/repo (your fork)
```

### Step 2: Create a Working Branch

```bash
# Clone your fork
git clone https://github.com/yourusername/repo.git
cd repo

# The main branch tracks upstream
git checkout main

# Create a new working branch for your customizations
git checkout -b foo
```

### Step 3: Set Up gitrans Patch Directory

Choose one of the following locations for your patch script:

**Option A: Use `.gitrans` directory**
```bash
mkdir -p .gitrans
cd .gitrans
```

**Option B: Use `.github` directory**
```bash
mkdir -p .github
cd .github
```

### Step 4: Initialize Go Module

```bash
# Inside .gitrans or .github directory
go mod init git_patch
```

Add dependencies to `go.mod` as needed:
```go
module git_patch

go 1.21

require (
    // Add gitrans and other dependencies here
)
```

### Step 5: Create Patch Script

Create `git_patch.gox` in the `.gitrans` or `.github` directory:

```go
// git_patch.gox
import (
    "github.com/yourorg/gitrans"
    "fmt"
)

// Initialize gitrans and get upstream commit from main branch
gitrans.Init("main")  // Specify target branch

// Example: Update version information
gitrans.ReplaceInFile("version.go",
    `const Version = "1.0.0"`,
    `const Version = "1.0.0-custom"`)

// Example: Add custom configuration
gitrans.InsertAfter("config/app.yaml",
    "# Settings",
    `
# Custom settings
custom_feature: enabled
custom_endpoint: "https://custom.example.com"`)

// Example: Create a new custom file
gitrans.CreateFile("internal/custom/integration.go", `package custom

import "fmt"

// CustomIntegration provides custom functionality
func CustomIntegration() {
    fmt.Println("Custom integration initialized")
}
`)

// Example: Modify all Go files matching a pattern
gitrans.ForEachFile("**/*.go", func(filepath) {
    gitrans.ReplaceInFile(filepath,
        `"github.com/upstream/package"`,
        `"github.com/yourusername/package"`)
})

// Apply all patches to the working branch (foo)
gitrans.Apply()

fmt.Println("Patches applied successfully!")
```

### Step 6: Run gitrans

Execute the patch script:

```bash
# Inside .gitrans or .github directory
xgo run .
```

**What happens:**
1. gitrans reads the upstream commit from the target branch (`main`)
2. Applies all patches defined in `git_patch.gox`
3. Modifies files in the current working branch (`foo`)
4. Reports success or any errors

### Step 7: Review and Commit Changes

```bash
# Return to repository root
cd ..

# Review the changes made by gitrans
git status
git diff

# Add all changes
git add .

# Commit with a descriptive message
git commit -m "Apply custom patches via gitrans"

# Push the working branch to remote
git push origin foo
```

## Project Structure

After setup, your repository structure should look like this:

```
your-repo/
├── .gitrans/                    # Patch script location (Option A)
│   ├── git_patch.gox           # Your patch script
│   ├── go.mod                  # Go module definition
│   └── go.sum                  # Go module checksums
│
# OR
│
├── .github/                     # Patch script location (Option B)
│   ├── git_patch.gox           # Your patch script
│   ├── go.mod                  # Go module definition
│   └── go.sum                  # Go module checksums
│
├── src/                         # Source code (modified by patches)
├── config/                      # Configuration (modified by patches)
├── internal/                    # Internal packages (may include custom code)
└── ...                          # Other upstream files
```

## Complete Example

Here's a complete example of a `git_patch.gox` file:

```go
// .gitrans/git_patch.gox
import (
    "github.com/yourorg/gitrans"
    "fmt"
    "strings"
)

// Initialize gitrans with target branch
gitrans.Init("main")

println("Starting gitrans patch process...")

// 1. Update version and branding
gitrans.ReplaceInFile("cmd/app/version.go",
    `AppName = "UpstreamApp"`,
    `AppName = "CustomApp"`)

gitrans.ReplaceInFile("cmd/app/version.go",
    `Version = "`,
    `Version = "custom-`)

// 2. Add custom configuration file
gitrans.CreateFile("config/custom.yaml", `
# Custom Configuration
api:
  endpoint: "https://api.custom.example.com"
  timeout: 30s
  
features:
  custom_analytics: true
  custom_reporting: true
`)

// 3. Integrate custom analytics
gitrans.InsertAfter("internal/server/server.go",
    `import (`,
    `
    "github.com/yourusername/repo/internal/custom"`)

gitrans.InsertAfter("internal/server/server.go",
    `func (s *Server) Start() error {`,
    `
    // Initialize custom integration
    custom.CustomIntegration()
`)

// 4. Update all import paths
gitrans.ForEachFile("**/*.go", func(filepath) {
    content := gitrans.ReadFile(filepath)
    if strings.Contains(content, "github.com/upstream/") {
        gitrans.ReplaceInFile(filepath,
            `github.com/upstream/repo`,
            `github.com/yourusername/repo`)
    }
})

// 5. Add custom middleware
gitrans.CreateFile("internal/custom/middleware.go", `package custom

import "net/http"

func CustomMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Custom logic here
        w.Header().Set("X-Custom-Header", "true")
        next.ServeHTTP(w, r)
    })
}
`)

// 6. Modify Dockerfile for custom base image
if gitrans.FileExists("Dockerfile") {
    gitrans.ReplaceInFile("Dockerfile",
        `FROM golang:1.21`,
        `FROM golang:1.21-alpine`)
}

// Apply all patches
gitrans.Apply()

fmt.Println("✓ All patches applied successfully!")
fmt.Println("✓ Working branch updated with customizations")
fmt.Println("→ Review changes and commit when ready")
```

## Updating from Upstream

When the upstream repository releases new updates:

### Step 1: Update Your Target Branch

```bash
# Switch to target branch
git checkout main

# Add upstream remote (first time only)
git remote add upstream https://github.com/original/repo.git

# Fetch and merge upstream changes
git fetch upstream
git merge upstream/main

# Push updated target branch to your fork
git push origin main
```

### Step 2: Reapply Patches to Working Branch

```bash
# Switch to your working branch
git checkout foo

# Run gitrans to reapply patches
cd .gitrans  # or .github
xgo run .
cd ..
```

### Step 3: Handle Conflicts (if any)

If upstream changes conflict with your patches:

1. Review the error messages from gitrans
2. Update `git_patch.gox` to accommodate upstream changes
3. Run `xgo run .` again
4. Test the generated code

### Step 4: Commit and Push

```bash
git add .
git commit -m "Update to upstream v2.0.0 with custom patches"
git push origin foo
```

## gitrans API Reference

### Initialization

```go
// Initialize gitrans with target branch name
gitrans.Init(targetBranch string)

// Example
gitrans.Init("main")
gitrans.Init("develop")
```

### File Operations

```go
// Replace exact text in file
gitrans.ReplaceInFile(filepath, oldText, newText string)

// Replace using regex pattern
gitrans.ReplaceRegex(filepath, pattern, replacement string)

// Insert content after a marker line
gitrans.InsertAfter(filepath, marker, content string)

// Insert content before a marker line
gitrans.InsertBefore(filepath, marker, content string)

// Delete lines between two markers (inclusive)
gitrans.DeleteBetween(filepath, startMarker, endMarker string)

// Create a new file with content
gitrans.CreateFile(filepath, content string)

// Remove a file
gitrans.RemoveFile(filepath string)

// Copy file from source to destination
gitrans.CopyFile(src, dst string)

// Read file contents
gitrans.ReadFile(filepath string) string

// Write content to file
gitrans.WriteFile(filepath, content string)
```

### Bulk Operations

```go
// Apply function to all files matching glob pattern
gitrans.ForEachFile(pattern string, fn func(filepath string))

// Example: Update all Go files
gitrans.ForEachFile("**/*.go", func(filepath) {
    gitrans.ReplaceInFile(filepath, "old", "new")
})

// Example: Update specific directory
gitrans.ForEachFile("internal/**/*.go", func(filepath) {
    // Process each file
})
```

### Conditional Operations

```go
// Check if file exists
if gitrans.FileExists(filepath string) bool {
    // File exists, apply patch
}

// Check if directory exists
if gitrans.DirExists(dirpath string) bool {
    // Directory exists
}

// Get upstream version/tag
version := gitrans.UpstreamVersion() string

// Conditional patching based on version
if version >= "2.0.0" {
    // Apply version-specific patches
}
```

### Structured Data Operations

```go
// Read and modify JSON
config := gitrans.ReadJSON(filepath string) map[string]any
config["new_field"] = "value"
gitrans.WriteJSON(filepath, config)

// Read and modify YAML
data := gitrans.ReadYAML(filepath string) map[string]any
data["custom"]["setting"] = true
gitrans.WriteYAML(filepath, data)

// Read and modify TOML
settings := gitrans.ReadTOML(filepath string) map[string]any
gitrans.WriteTOML(filepath, settings)
```

### Utility Functions

```go
// Execute shell command
output := gitrans.Exec(command string, args ...string) string

// Example
gitrans.Exec("go", "generate", "./...")

// Get current working directory
cwd := gitrans.Getwd() string

// Change directory
gitrans.Chdir(path string)

// Apply all queued patches
gitrans.Apply()
```

## Best Practices

### 1. Keep Patches Focused and Documented

```go
// Good: Clear, documented patches
gitrans.Init("main")

// Patch 1: Update branding
gitrans.ReplaceInFile("version.go",
    `AppName = "Upstream"`,
    `AppName = "Custom"`)

// Patch 2: Add custom config
gitrans.CreateFile("config/custom.yaml", content)

// Patch 3: Integrate custom module
gitrans.InsertAfter("main.go", marker, code)

gitrans.Apply()
```

### 2. Use Version Checks for Compatibility

```go
version := gitrans.UpstreamVersion()

if version >= "2.0.0" {
    // New API in v2.0.0+
    gitrans.ReplaceInFile("client.go",
        `OldAPI()`,
        `NewAPI()`)
} else {
    // Legacy API for older versions
    gitrans.ReplaceInFile("client.go",
        `LegacyCall()`,
        `CustomLegacyCall()`)
}
```

### 3. Test Patches Regularly

Create a test script alongside your patch:

```go
// .gitrans/test.gox
import "testing"

func TestPatches() {
    // Run patches
    gitrans.Init("main")
    // ... your patches ...
    gitrans.Apply()
    
    // Verify critical files exist
    assert(gitrans.FileExists("config/custom.yaml"))
    
    // Verify content was modified
    content := gitrans.ReadFile("version.go")
    assert(strings.Contains(content, "CustomApp"))
}
```

### 4. Use Variables for Repeated Values

```go
const (
    customEndpoint = "https://api.custom.com"
    customVersion  = "custom-1.0"
)

gitrans.ReplaceInFile("config.go",
    `Endpoint = "..."`,
    `Endpoint = "` + customEndpoint + `"`)
```

### 5. Handle Optional Files Gracefully

```go
// Only patch if file exists
if gitrans.FileExists("optional/feature.go") {
    gitrans.ReplaceInFile("optional/feature.go",
        "old", "new")
}

// Create file only if it doesn't exist
if !gitrans.FileExists("config/custom.yaml") {
    gitrans.CreateFile("config/custom.yaml", content)
}
```

## Troubleshooting

### Patch Fails to Apply

**Problem:** `ReplaceInFile` doesn't find the text to replace.

**Solution:**
- Check that the target text exists in the current upstream version
- Use `gitrans.ReadFile()` to inspect file contents
- Add version checks to handle different upstream versions

```go
content := gitrans.ReadFile("version.go")
println("Current content:", content)

if strings.Contains(content, "OldPattern") {
    gitrans.ReplaceInFile("version.go", "OldPattern", "NewPattern")
}
```

### Merge Conflicts After Upstream Update

**Problem:** Upstream changed files that your patches modify.

**Solution:**
- Review upstream changes: `git diff main`
- Update `git_patch.gox` to work with new upstream code
- Test patches: `xgo run .`

### Patches Applied Multiple Times

**Problem:** Running `xgo run .` multiple times duplicates changes.

**Solution:**
- Always start from a clean state by resetting your working branch
- Or make patches idempotent (safe to run multiple times)

```bash
# Reset working branch to target branch state
git checkout foo
git reset --hard main

# Then reapply patches
cd .gitrans
xgo run .
```

### Go Module Dependencies

**Problem:** `go.mod` dependencies not resolving.

**Solution:**
```bash
cd .gitrans  # or .github
go mod tidy
go get github.com/yourorg/gitrans@latest
```

## Advanced Examples

### Multi-Step Transformation

```go
gitrans.Init("main")

// Step 1: Backup original files
gitrans.CopyFile("config/app.yaml", "config/app.yaml.original")

// Step 2: Transform configuration
config := gitrans.ReadYAML("config/app.yaml")
config["database"]["host"] = "custom.db.host"
config["features"]["custom"] = true
gitrans.WriteYAML("config/app.yaml", config)

// Step 3: Generate custom code from template
template := gitrans.ReadFile("templates/handler.tmpl")
code := strings.ReplaceAll(template, "{{.Package}}", "custom")
gitrans.CreateFile("internal/custom/handler.go", code)

gitrans.Apply()
```

### Platform-Specific Patches

```go
import "runtime"

gitrans.Init("main")

// Apply platform-specific patches
if runtime.GOOS == "linux" {
    gitrans.CreateFile("scripts/install-linux.sh", linuxScript)
} else if runtime.GOOS == "darwin" {
    gitrans.CreateFile("scripts/install-macos.sh", macScript)
}

gitrans.Apply()
```

### Integration with CI/CD

Create `.github/workflows/update-patches.yml`:

```yaml
name: Update Patches

on:
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          ref: foo
          
      - uses: actions/setup-go@v4
        with:
          go-version: '1.21'
          
      - name: Install XGo
        run: go install github.com/goplus/gox/xgo@latest
        
      - name: Fetch upstream updates
        run: |
          git remote add upstream https://github.com/original/repo.git
          git fetch upstream
          git checkout main
          git merge upstream/main
          git push origin main
          
      - name: Apply patches
        run: |
          git checkout foo
          cd .gitrans
          xgo run .
          
      - name: Commit and push
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Auto-update from upstream" || true
          git push origin foo
```

## FAQ

**Q: Why not just use Git patches or rebase?**

A: Traditional Git patches are brittle and break when upstream code changes structure. gitrans uses semantic transformations that adapt to code changes.

**Q: Can I have multiple working branches with different patches?**

A: Yes! Create different branches (foo, bar, baz) with different `.gitrans/git_patch.gox` files.

**Q: What happens if my patch can't be applied?**

A: gitrans will report an error and stop. You'll need to update your `git_patch.gox` to handle the new upstream structure.

**Q: Can I use gitrans with private repositories?**

A: Yes, gitrans works with any Git repository, public or private.

**Q: Do I need to commit the generated code?**

A: Yes, commit both the patch script (`.gitrans/git_patch.gox`) and the generated code on your working branch.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[Your chosen license]

## Support

- **Issues**: [GitHub Issues](https://github.com/yourorg/gitrans/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourorg/gitrans/discussions)
- **Documentation**: [Full Documentation](https://gitrans.dev)

---

**gitrans** - Transform your forks, not your workflow.
