# CloudBox CLI installation

## Overview

CloudBox CLI is a tool for working with cloud files. 

This guide is written for the CLI 1.4.0 version.

## Prerequisites

Supported operating systems: Windows, macOS, Linux.

## Installation

1. install Python. Python 3.10 or later is required. Download Python from the [official website](https://www.python.org/downloads/).

2. If your Python version is lower than 3.10, you must update Python.

3. Since the guide is prepared for the 1.4.0 version only, we cannot guarantee, that all described commands run correctly in other versions. So, please install CloudBox using the command below:

```bash
pip install cloudbox-cli==1.4.0
```

To verify the installation, run the command:

```bash
cloudbox --version
```

TODO Describe what to do if your version is newer.
> Question for the developer. What to do if your version is newer then 1.4.0?

Expected result:

```bash
CloudBox CLI 1.4.0
```

If the `cloudbox` command was not found, you must check whether the `PATH` environment variable contains the installed Python scripts directory.

Command without arguments displays information about the service and the list of the commands:

```bash
cloudbox
```

## Configuration

Before uploading files, you need to configure authentication.

1. Get the token: 

`CloudBox Dashboard → Settings → API Tokens`

Token is stored in the local configuration file `cloudbox upload /home/user/Documents/report.pdf`. It is unencrypted.

2. You can store an API token locally. To do this, run the `cloudbox config --token` command. It does not change your cloud account settings.

> Question for the developer. What does this command do? Is this command really saves the token locally? Looks like user needs to enter it in the CLI interface. 

3. To configure the CLI, you should use use the interactive input:

```bash
cloudbox config
```

After running the last command, the program shows the invitation to input:

```text
Enter your API token:
```

During the input, symbols are not displayed on the screen.

One additional option is running the following command:

```bash
cloudbox config --token YOUR_TOKEN
```

Here, `YOUR_TOKEN` in the token that you need to type. It is a less safely way, because you transfer a confidential data without appropriate encrypting.

## Token security

There are 3 different risks:

| Risk | Why it is unsafe |
|:-|-:|
|Command history | Token can be saved in the shell history during transferring through the command argument|
|Local storage | Token is stored without encryption|
|Compromise | If somebody has access to your token, you need dismiss it.|

You can dismiss the compromised token and create a new one: CloudBox Dashboard → Settings → API Tokens.

4. Expected result after entering the token:

```text
Configuration saved.
```

## Uploading files

CloudBox CLI supports all file types. Maximum file size - 100 MB.

To upload a file, use the `cloudbox upload` command. For example:

```bash
cloudbox upload file.txt
```

In this example:

1. `file.txt` is a name of an uploading file.
2. You must specify the file path. CLU supports absolute and relative paths. The relative paths is counted from the current directory. For example, if you file lays in the `Projects` directory, you can use options like these:
|Command|Which file will be uploaded|
|:-|-:|
|cloudbox upload file.txt|File from the current directory|
|cloudbox upload ../Documents/report.pdf|File from the `Documents` directory|
|cloudbox upload /home/user/Documents/report.pdf|File on the absolute path|
3. If the path includes spaces, put it in quotes, for example:

```bash
cloudbox upload "/home/user/My Documents/report.pdf"
```

After a successful upload, the CLI displays:

```text
Upload successful: file.txt
```

You can see the uploaded file in the File section of the CloudBox Dashboard.

## Troubleshooting

If something doesn't work, try reinstalling the application or contact support.

| Error message | Reason | What you can do to solve the problem |
|:-|:-:|-:|
| Invalid token | API token is invalid | Create a new token in the Cloudbox Dashboard and configure CLI one more time. |
| File not found |	The specified file was not found | Check the path to the file according the Uploading file section. |
| File size exceeds 100 MB | The maximum file size has been exceeded | Try to compress the file, divide it by parts or chose another file. |
| The `Cloudbox` command does not found || Check the path |
| The Python version is unsupported || Update the Python | 

---

# Questions for the Developer

I leave the questions exactly right below the places i didn't understand properly.

---

# Editorial Decisions

- Moved information between sections.
- Made the documentation more specifically according the developer answers..
- Added a few more questions to developers.
