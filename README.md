# Working Folder

This repository is set up to receive and organize data files.

## Folder Structure

```
/
├── data/
│   ├── raw/         # Upload your original/unprocessed files here
│   └── processed/   # Output from processing goes here
├── scripts/         # Processing scripts
└── README.md
```

## How to Add Files

Copy your files into the appropriate folder:

```bash
cp /path/to/yourfile.csv /home/user/test/data/raw/
```

Then stage and commit:

```bash
cd /home/user/test
git add data/raw/yourfile.csv
git commit -m "Add data file"
```
