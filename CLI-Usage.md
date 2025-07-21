# 🚀 CLI Usage

This page documents how to use the **GhLangStats** CLI tool to analyze public GitHub repositories, user profiles, or local directories to extract language and framework statistics.


---

## 📦 Prerequisites

Before using the CLI, make sure you have:

- Cloned the [repository](https://github.com/insanerest/GhLangStats)
- Installed dependencies:  
  ```bash
  npm install
  ```
- Node.js v18+ installed

> [!NOTE]
> I will be using `ghlangstats` to reference the CLI. If not yet linked, replace `ghlangstats` with `node ./bin/cli.js` <br>
> To link: Review [this](https://github.com/insanerest/GhLangStats/wiki/Installation-Guide) Page. <br>
>💡 If using `node ./bin/cli.js`, make sure you are in the root directory of the project. If globally linked, `ghlangstats` can be used from any directory.

---

## 🧠 Basic Command

```bash
ghlangstats -r <repo_url>
ghlangstats -u <username>
ghlangstats -d <directory_path>
```

Example:

```bash
ghlangstats -u insanerest
```

This will output a formatted summary of languages and frameworks used across all of that user's public repositories.

---

## 📌 Options

These are all the CLI flags:

| Flag                 | Description                                                    |
|----------------------|--------------------------------------------------------------  |
| `-f, --format <type>`| Output format: `console` (default), `json`, or `markdown`      |
| `-r, --repo <url>`   | Point to a GitHub repo URL to analyze its language usage       |
| `-u, --user <user>`  | Point to a GitHub profile to analyze its language usage        |
| `-d <directory>`     | Point to a directory to analyze its language usage             |
| `--help`             | Show usage and flag descriptions                               |
| `--version`          | Show current version of GhLangStats                            |
| `--exclude=<pattern>`| Exclude files or globs (e.g., `--exclude="*.ts"`) from analysis|


## 📘 Examples

> [!IMPORTANT]
> the CLI by default ignores `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.gitignore`, and `readme.md`

### 🔧 Example: Output language usage of a GitHub profile in JSON Format

**Command:**
```bash
ghlangstats -u insanerest --format json
```

**Output:**
```json
  {
  "frameworks": [
    "React"
  ],
  "languages": {
    "JavaScript": {
      "files": 24,
      "bytes": 43728,
      "bytesPercent": "27.06"
    },
    "HTML": {
      "files": 4,
      "bytes": 11371,
      "bytesPercent": "7.04"
    },
    "CSS": {
      "files": 8,
      "bytes": 24645,
      "bytesPercent": "15.25"
    },
    "JavaScript (JSX)": {
      "files": 29,
      "bytes": 57797,
      "bytesPercent": "35.76"
    },
    "Dockerfile": {
      "files": 1,
      "bytes": 536,
      "bytesPercent": "0.33"
    },
    "TypeScript": {
      "files": 3,
      "bytes": 11080,
      "bytesPercent": "6.86"
    },
    "Python": {
      "files": 11,
      "bytes": 12244,
      "bytesPercent": "7.58"
    },
    "Shell": {
      "files": 1,
      "bytes": 218,
      "bytesPercent": "0.13"
    }
  },
  "other": {
    "JSON": {
      "files": 5,
      "bytes": 1588
    }
  },
  "totals": {
    "totalBytes": 163207,
    "totalFiles": 1530,
    "languageBytes": 161619,
    "otherBytes": 1588
  }
}
```

### 🔧 Example: Output language usage of a GitHub repo in Markdown Format

**Command:**
```bash
ghlangstats -r https://github.com/syvixor/skills-icons -f markdown
```

**Output:**

```md
### 🧠 Frameworks Detected: None

### 📊 Language Statistics

| Language   | Files | Bytes   | Bytes % |
|------------|-------|---------|---------|
| Dockerfile | 1     | 536     | 4.67%   |
| TypeScript | 3     | 10,937  | 95.33%  |


### 📊 Other Statistics

| Language   | Files | Bytes   |
|------------|-------|---------|
| JSON       | 1     | 238     |

### 📦 Totals

- **Total Files**: 702
- **Total Bytes**: 11,711

```


### 🔧 Example: Excluding all the .js and .scss files in a repo

**Command:**
```bash
ghlangstats -r https://github.com/github/docs --exclude="*.js,*.scss" -f json
```

**Output:**
```json
{
  "frameworks": [
    "React"
  ],
  "languages": {
    "Dockerfile": {
      "files": 1,
      "bytes": 6025,
      "bytesPercent": "0.36"
    },
    "TypeScript": {
      "files": 339,
      "bytes": 1139557,
      "bytesPercent": "68.50"
    },
    "TypeScript (TSX)": {
      "files": 191,
      "bytes": 505632,
      "bytesPercent": "30.40"
    },
    "Shell": {
      "files": 9,
      "bytes": 9484,
      "bytesPercent": "0.57"
    },
    "HTML": {
      "files": 1,
      "bytes": 2768,
      "bytesPercent": "0.17"
    }
  },
  "other": {
    "Markdown": {
      "files": 6357,
      "bytes": 16936952
    },
    "CSV": {
      "files": 2,
      "bytes": 268520
    },
    "YAML": {
      "files": 348,
      "bytes": 1658822
    },
    "Text": {
      "files": 3,
      "bytes": 103528
    },
    "JSON": {
      "files": 114,
      "bytes": 253735871
    },
    "XML": {
      "files": 2,
      "bytes": 23540
    }
  },
  "totals": {
    "totalFiles": 10004,
    "languageBytes": 1663466,
    "otherBytes": 272727233,
    "totalBytes": 274390699
  }
}

```

> [!NOTE]
> Globs should be comma-separated without spaces.

## Adding a GitHub Token

To add a GitHub token, create a `.env` file in the root of the project and set the `GITHUB_TOKEN` to your GitHub token
```env
GITHUB_TOKEN=YOUR_TOKEN_HERE
```

> [!WARNING]
> **You should NEVER commit the .env file to the repo. ALWAYS MAKE SURE IT IS IN YOUR `.gitignore`**.

> [!NOTE]
> Ensure no whitespace surrounds the assignment operator (=), as it may result in incorrect parsing by dotenv.

