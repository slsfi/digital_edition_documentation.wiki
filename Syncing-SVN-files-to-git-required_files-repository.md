In the event that one's original XML files are stored in an SVN repository, these can be automatically synced into one's digital_edition_required_files repository.

For this, a command-line tool has been developed: https://github.com/slsfi/git_svn_synctool
The tool needs a configuration file to work, an example config is stored in the repository https://github.com/slsfi/git_svn_synctool/blob/master/example_config.yml

Once one has a configuration file written, the tool can operate through a simple cron job:

`00 22 * * * /path/to/python/virtualenv /path/to/tool/main.py /path/to/config.yml`

Or, if required, the script can be run through other automated means. (Jenkins, etc.)

#### Authentication
The tool authenticates towards SVN using a username and password, which is tested and confirmed compatible with Apache's mod_dav_svn module.
The tool has no built-in authentication system for the git repository, and instead relies on git handling that side.

It is thus necessary to have a passwordless SSH key set up for the user running the tool, in case the git repository is a private one.

Details on how to set up SSH key access for git can be seen here: https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh

#### Technical details
The git_svn_synctool operates by creating local copies of both the SVN primary repo and the git secondary repo, and ensures that any changes in the SVN repo are replicated in the git repo, optionally inside a subfolder.

If any conflicts arise from a replication task, the tool assumes that the SVN repo is the primary source of truth, and thus overwrites any conflicting changes in the git repo with the changes from the SVN repo.

This tool can operate in conjuction with the publisher.sh script of the digital_edition_api, in order to automatically sync changes in original XML files from SVN, and generate reading text versions of the changes for display on digital_edition_web sites.
