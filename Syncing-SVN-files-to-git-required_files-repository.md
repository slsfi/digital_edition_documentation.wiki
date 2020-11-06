In the event that one's original XML files are stored in an SVN repository, these can be automatically synced into one's digital_edition_required_files repository.

For this, a command-line tool has been developed: https://github.com/slsfi/git_svn_synctool
The tool needs a configuration file to work, an example config is stored in the repository https://github.com/slsfi/git_svn_synctool/blob/master/example_config.yml

Once one has a configuration file written, the tool can operate through a simple cron job:

`00 22 * * * /path/to/python/virtualenv /path/to/tool/main.py /path/to/config.yml`

Or, if required, the script can be run through other automated means. (Jenkins, etc.)

#### Technical details
The git_svn_synctool operates by creating local copies of both the SVN primary repo and the git secondary repo, and ensures that any changes in the SVN repo are replicated in the git repo, optionally inside a subfolder.

If any conflicts arise from a replication task, the tool assumes that the SVN repo is the primary source of truth, and thus overwrites any conflicting changes in the git repo with the changes from the SVN repo.

This tool can operate in conjuction with the publisher.sh script of the digital_edition_api, in order to automatically sync changes in original XML files from SVN, and generate reading text versions of the changes for display on digital_edition_web sites.