# DVC



# DataLad

## Create and "publish" dataset

* Create a dataset (git repo): `datalad create -c text2git <name-of-dataset>` and `cd` into it
* Optionally make larger text files be stored outside the git repo, in the 'annex' (by default the `text2git` config makes all text files be stored in the git repo): `nano .gitattributes` and change `...(mimeencoding=binary)and(largerthan=0)...` to `(mimeencoding=binary)or(largerthan=10kb)`
  * Then commit this change to the git repo
* Change to the newly created directory and copy some files there (can use `datalad download-url` to track provenance in metadata)
* Check status: `datalad status`
* Save (commit) its state: `datalad save -m "<message>"` (optionally specific specific files/folders to save)
* 


## Modify dataset


## Clone existing remote dataset (with metadata on GitHub and files on CyVerse)

* `datalad clone <github url>`
* Enable the 'siblings' (data storage remotes): run the `datalad siblings ...` command suggested in output of `clone` command. For CyVerse WebDAV, enter username and password when prompted.
* Check that the siblings were added: `datalad siblings`. You should see `origin`, `here`, and `cyverse`. `(+)` means it contains data files, not just pointers/metadata.
* Set up your repo to push data to cyverse whenever you commit metadata changes to github (from the root of the repo): `datalad create-sibling-github -d . <name-of-repo> --publish-depends cyverse --existing reconfigure`
  * It would be great if we could find a way to have this setting saved in the DataLad settings in the GitHub repo so all clones use it by default.
* Locally download a file/folder/glob: `datalad get <file/folder/glob>`
* Modify the data locally
* Push your changes datalad push --to origin
    * Note: I haven't figured out why it doesn't work to push data with `datalad push --to cyverse` the way it does if you're the one who created the dataset. (This is only relevant if you have not set up the repo to push to cyverse whenver commiting to github as instructed above. However, a workaround appears to be `datalad push --data anything` though I'm not completely sure what this is intended for.

* Sync (pointers/metadata only) with remote changes on GitHub: `datalad update --how merge`



