TODO

This wiki will eventually contain instructions for backing up SD cards and other media.

# Offsite Backups

* B2
* DynamoDB - file hashes

# Backing up files to the cloud

Instructions: https://rclone.org/commands/rclone_copy/

`rclone copy ND750-20170708-1 B2:kenley-photos/ND750-20170708 --bwlimit 0.625M --stats 30s -v`

`rclone copy NAS:Alpha/Media/ND750-20170812-1 B2:kenley-photos/ND750-20170812 --dry-run`

# Tools

mktorrent for .torrent file generation
