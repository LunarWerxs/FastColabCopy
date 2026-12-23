<a href="https://github.com/LunarWerxs/FastColabCopy"><img src="img/readme.webp" alt="FastColabCopy: copy files in Colab in seconds. 1,000 files, 14.3 seconds instead of 3 minutes 17" width="100%"></a>

# FastColabCopy

Copies lots of small files between Google Drive folders in Colab, 10 to 50 times faster than one at a time.

**[How to use it](#usage)** · [Examples](#examples) · [More examples](examples.md)

[![Stars](https://img.shields.io/github/stars/LunarWerxs/FastColabCopy?color=f6b02e)](https://github.com/LunarWerxs/FastColabCopy/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

```py
!wget https://raw.githubusercontent.com/LunarWerxs/FastColabCopy/main/fastcopy.py
!python fastcopy.py /gdrive/Shareddrives/Source/. /gdrive/Shareddrives/Destination
```

## TL;DR

- **Many files at once.** It copies with as many threads as you ask for.
- **One Python file.** Nothing to install.
- **Keeps your folders** the way they were.
- **Skip the big ones** with a size limit, or mirror a folder with `--sync`.

<img src="img/clip.gif" alt="FastColabCopy copying files in a Colab notebook" width="100%">

## Importing

Import from GitHub:
```py
!wget https://raw.githubusercontent.com/LunarWerxs/FastColabCopy/main/fastcopy.py
import fastcopy
```

Import from Google Drive:
```py
!cp /gdrive/MyDrive/fastcopy.py .
import fastcopy
```

## Usage

```sh
usage: fast-copy.py [-h HELP] source destination [-d DELETE] [-s SYNC] [-r REPLACE]

optional arguments:
  -h --help            show this help message and exit
  source                the drive you are copying from
  destination           the drive you are copying to
  -d --delete           delete the source files after copy
  -s --sync             delete files in destination if not found in source (do not use, if using with rsync)
  -r --replace          replace files if they exist
  -t --thread           set the amount of parallel threads used
  -l --size-limit       set max size of files copied (supports gb, mb, kb) eg 1.5gb
```
The `source` and `destination` fields are required. Everything else is optional.

## Examples

```py
from google.colab import drive
drive.mount('/gdrive', force_remount=False)
import os
!wget -q https://raw.githubusercontent.com/LunarWerxs/FastColabCopy/main/fastcopy.py
import fastcopy
!python fastcopy.py /gdrive/Shareddrives/Source/. /gdrive/Shareddrives/Destination --thread 20 --size-limit 400mb
```
If you want to see copy execution time:
```mod
!pip install -q ipython-autotime
%load_ext autotime
```
Check out <a href="examples.md">examples.md</a> for some more examples.

## Best Practice

Colab has wildly varying transfer speeds, because of this, the best we can offer are suggestions:
- For large groups of medium/small files, 15-40 threads seems to work best.
- For 50+ files with significantly varying sizes, try 2 sequentially copies. `-t 15 -l 400` then `-t 2`
- For files that are 100MB+, it is best to use 2 threads. It is still faster then rsync.   
- Currently `--sync` breaks if rsync is ran after. If you are mirroring drives. Disable `--sync` and use the rsync's `--delete` function.

## Credits

- Credit to [ikonikon](https://github.com/ikonikon/fast-copy) for the base multi-threading code.   
- Thanks to [@Ostokhoon](https://www.freelancer.com/u/Ostokhoon) for ALL argument and folder hierarchy functionality.

## Acknowledgements

This project is tested with BrowserStack.
<a href="https://www.bugsnag.com/"><img src="https://avatars.githubusercontent.com/u/1058895?v=4" alt="BugSnag" width="20" align="top"></a> Error monitoring is provided free by [BugSnag](https://www.bugsnag.com/) through its open source program.

## What FastColabCopy is

<details>
<summary>The longer description</summary>

FastColabCopy is a Python script for parallel (multi-threading) copying of files between two locations. Currently developed for Google-Drive to Google-Drive transfers using Google-Colab. This script frequently achieves 10-50x speed improvements when copying numerous small files. It does the job people often use `rsync`, `cp` or `rclone` for in a Colab notebook. FastColabCopy is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

</details>

## Sponsors

Application performance monitoring sponsored by [AppSignal](https://www.appsignal.com/)

[![Scout APM](https://www.scoutapm.com/assets/images/logos/scout-wordmark.svg)](https://www.scoutapm.com) Application monitoring sponsored by Scout APM

[GitBook](https://www.gitbook.com/) supports this project with a free Community plan for its documentation.
