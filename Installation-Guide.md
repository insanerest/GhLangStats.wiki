# 📦 Installation Guide

This guide explains how to set up and run **GhLangStats** locally from source.

---

## 🔧 Requirements

- [Node.js](https://nodejs.org) **v18.0.0 or higher** (recommended: v20+)
- Git installed (`git` command)
- Internet access to query GitHub’s public API

---

## 📥 Clone the Repository

Clone the GhLangStats repository to your local machine:

```bash
git clone https://github.com/insanerest/GhLangStats.git
cd GhLangStats
```

---

## ⚙️ Install Dependencies

Install the required Node.js dependencies:

```bash
npm install
```

---

## 🚀 Run GhLangStats CLI Locally

Run the CLI directly via `node`:

```bash
node ./bin/cli.js <options>
```

> [!NOTE]
> All available options can be found by typing `node ./bin/cli.js --help` or `node ./bin/cli.js -h `

Example:

```bash
node ./bin/cli.js -u insanerest
```

---

## 🚀 Linking it globally

To link the CLI globally for use as `ghlangstats <options>`:

1. Head into the root folder of the project.
2. Then type:

 ```bash
npm run linkcli
```


3. To verify it has been linked, type:


```bash
ghlangstats -V
```


---

## 📦 Using as a Module

In your own Node.js project, you can import and use GhLangStats source code by referencing the cloned repo or by copying relevant files.

Example usage:

```js
const getUserStats = require('./path-to-ghlangstats/src/fetchers/getUserStats.js');
const getRepoStats = require('./path-to-ghlangstats/src/fetchers/getRepoStats.js');

(async () => {
  const profileResult = await getUserStats('insanerest');
  const repoResult = await getRepoStats('https://github.com/insanerest/GhLangStats');
  console.log(profileResult,repoResult);
})();
```


---

## ⚠️ Troubleshooting

| Problem                             | Solution |
|-------------------------------------|----------|
| Missing dependencies or errors     | Run `npm install` again in the project root |
| `node` command not found           | Install Node.js and ensure it is in your system PATH |
| Permission issues                  | Ensure you have read/write access to the cloned directory |

---

## 🔁 Updating GhLangStats

Pull the latest changes from the repo and reinstall dependencies:

```bash
git pull origin main
npm install
```

---

## ✅ Verify Setup

Run the CLI and check for version output:

```bash
node ./bin/cli.js --version
# or ghlangstats --version if linked
```

Expected output:

```
ghlangstats v1.x.x
```

---

## ➡️ Next Step

Continue to:

➡️ [CLI Usage](./CLI-Usage)

---