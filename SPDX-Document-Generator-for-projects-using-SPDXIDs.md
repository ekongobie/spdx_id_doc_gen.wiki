# Project: SPDX Document Generator for projects using SPDXIDs
# Author: Ekong Obie Philip
# Mentors: Kate Stewart, Uday Korlimarla, Matthew Crawford
# Link to all work done: https://github.com/ekongobie/spdx_id_doc_gen

# Project abstract:
Forward thinking open source projects are adopting SPDXIDs in source files.
With these easy to find "SPDX-License-Identifier:" strings, generating an SPDX document for a project is a matter of iterating over the files in a project and extracting the information from these SPDXIDs and calculating checksums. Creating an open source tool to do this will aid these projects in generating accurate SBOM information at release time. This tool should be implemented as a command line, so it can be incorporated into builds, and options can be added.

# Project importance:
According to SPDX, SPDX IDS are:
An easy way to label your source code's licenses
Needs only one new comment line per file
Human-readable and machine readable
They can:
Determine easily which licenses apply to a file
Standardize licenses in source code, docs and others
Eliminate error-prone parsing of license headers
Decrease confusion by using the SPDX License List
Goal is that projects that use SPDX identifiers can automatically generate a SPDX document as a Software Bill of Materials (SBOM) on demand (build, release, etc.). 
In Order to achieve this, I shall implement a python command line application that can iterate over a given repository link, generate checksums and can be incorporated into builds.

# Workplan:

## Study project prerequisites and tools:
These tools included:
kernelscan
reuse tool
tools-python
In my case, the more important tools were Kernelscan, which was used to scan the files in the directory and obtain information on all files, and tools-python which was used to make spdx document related tasks, such as the creation and writing in the spdx file.

## Create a basic command-line python project:
I created a python project, and pushed it on github. Using some kernelscan functions, I was able to scan files in any directory for spdx-ids. I outputted the scan results on the terminal into a json format. This information included:
file name/path 
spdx-id present in file
scanned (boolean)
fileType
file checksum

## Obtain the package and document creation information:
I obtained this information following the spdx specification.

## Verify the validity of the spdx document:
In Order to do this, I used spdx-tools, by setting valid=True while creating the spdx file. This way, if the file to be generated is not valid, an error message will be returned and the file will not be created.
Test the tool against several projects:
The tool was tested against the following projects:
Zephyr
Poky
Pseudo
ptest-runner
openembedded-core
bitbake
Linux

As a final test, I tested the project against itself.

## Skip files:
Using python glob, I added the functionality to be able to skip files during scan, using patterns from glob. These patterns can be specified in the command that scans a repo.

# How to install:
## Create virtualenv
python3 -m venv spdx_id_env
## Go to virtualenv
cd spdx_id_env
## Clone repo
git clone https://github.com/ekongobie/spdx_id_doc_gen.git
## Activate virtualenv
source bin/activate
## go to package folder
cd spdx_id_doc_gen
## Install requirements
pip install -r requirements.txt
## Install package
pip install -e .



# How to use:
CD to the repository which you want to scan:
activate the virtual environment of the tool
scan the repository
Extra options during scan

# Final notes:
This was a challenging and interesting project. I did much research, meetings, and improved as a software developer. I look forward to this experience as long as I can. However, I will keep contributing to spdx and I look forward to that.


