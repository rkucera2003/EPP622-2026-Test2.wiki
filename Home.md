Welcome to the EPP622-2026-Test2 wiki!

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Ryan Kucera

Server: sphinx

Repository URL: https://github.com/rkucera2003/EPP622-2026-Test2/wiki

## Setup

Create directory and symbolically link provided files.

```bash
# Create test2 directory
mkdir test2
cd test2
# Create subdirectories
mkdir check
mkdir ref
mkdir reads
# symbolically link all content to respective directories
cd reads
ln -s ../../../test2/reads/*fastq.gz .
cd ../check
ln -s ../../../test2/check/* .
cd ../ref
ln -s ../../../test2/ref/* .
```