# OpenAPI Tool

A command-line tool for processing OpenAPI specification files.

## Installation

### Install via go install

```bash
go install github.com/2minchul/openapi_tool/cmd/openapi_fix_enum_prefix@latest
```

This will install the `openapi_fix_enum_prefix` binary to your `$GOPATH/bin` directory.

Make sure `$GOPATH/bin` is in your PATH:

```bash
export PATH=$PATH:$(go env GOPATH)/bin
```

### Install from source

```bash
# Clone the repository
git clone https://github.com/2minchul/openapi_tool.git
cd openapi_tool

# Install the tool
go install ./cmd/openapi_fix_enum_prefix
```

## Features

### openapi_fix_enum_prefix

Automatically processes enum values in OpenAPI/Swagger YAML files by:
- Removing common prefixes from enum values
- Converting enum values to lowercase
- Preserving the original file structure and indentation

This is particularly useful when enum values have redundant prefixes (e.g., `STATUS_ACTIVE`, `STATUS_INACTIVE`, `STATUS_PENDING` → `active`, `inactive`, `pending`).


## Usage

### openapi_fix_enum_prefix

```bash
openapi_fix_enum_prefix <inputFileName>
```

**Note:** This tool modifies the file in-place. Make sure to backup your files before running.

#### Example

Given an OpenAPI YAML file with enum values:

```yaml
status:
  type: string
  enum:
    - STATUS_ACTIVE
    - STATUS_INACTIVE
    - STATUS_PENDING
```

Running the tool:

```bash
openapi_fix_enum_prefix openapi.yaml
```

Will transform it to:

```yaml
status:
  type: string
  enum:
    - active
    - inactive
    - pending
```
