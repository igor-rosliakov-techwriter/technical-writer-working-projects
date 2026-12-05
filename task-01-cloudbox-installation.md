# CloudBox CLI installation

## Overview

CloudBox CLI is a tool for working with cloud files. 

## Prerequisites

CLI version - 1.4.0.

Supported operating systems: Windows, macOS, Linux.

CloudBox CLI supports all file types. Maximum file size - 100MB.

## Installation

**First**, install Python. Python 3.10 or later is required. Download Python from the [official website.](https://www.python.org/downloads/)

**Second**, install CloudBox using the command:

```bash
pip install cloudbox-cli
```

To  check whether the installation was successfull, run the command:

```bash
cloudbox --version
```

Expected result:

```bash
CloudBox CLI 1.4.0
```

If the `cloudbox` command was not found, you must check whether the `PATH` environment variable contains the installed Python scripts directory.

If the Python version lower than 3.10, you must update Python.

To use, run:

```bash
cloudbox
```

## Configuration

Before uploading files, you need to configure your account.

**Step 1.** Get the token: 

`CloudBox Dashboard → Settings → API Tokens`

**Step 2.** You can store an API token locally. To do this, run the `cloudbox config --token` command. It does no change a cloud account options.

**Step 4.** To configure the CLI, run the following command:

```bash
cloudbox config --token YOUR_TOKEN
```

Expected result:

```bash
Configuration saved.
```

## Uploading files

To upload a file, use the `cloudbox upload` command. For example:

```bash
cloudbox upload file.txt
```

After successfully uploading CLI displays:

```bash
Upload successful: file.txt
```

You can see uploaded file in the File section of the CloudBox manage panel.

## Troubleshooting

If something doesn't work, try reinstalling the application or contact support.

| Error message | Reason |
|:-|-:|
|Invalid token | API token is invalid|
|File not found |	Specified file does not found|
|File size exceeds 100 MB | Max file size is exceed|


---

# Questions for the Developer

- Can i use other ways to authorize?
- Are there any specifics of token storage?
- Can i use safely way to get the token beside the transfer it command line?

---

# Editorial Decisions

I would like to make our documentation more specific. To do this, i made several things:
- Deleted speaking-style phrases that do not have practical usage.
- Added *TODO* comments to fill the gaps of instructions.
- Separated fuzzy instructions for the steps.

Now i will be waiting answers on my questions for continuing the work.
