# Copyright and License
A license is really important for an open-source project.\
The license can't be removed for whatever use of the original project.\
Pretty much everything we use now is a combination of open source and close source.\
If the software has no license, can't use it at all except asking the owner to include a license first.\
D3 - Data-Driven Documents, a good open-source project on GitHub for making data-based documents. Mark for potential future use. https://d3js.org/

# Git and version control
Distributed version control system.\
Forking and then taking something that is split off and merging it back again.\
A distributed content-addressable file system.\

While learning this, tried to follow and use code command in WSL but failed, stating "code command not found" while it's working perfectly fine on Powershell. After searched a lot of solutions on the Internet, this issue on the VS CODE GitHub: https://github.com/microsoft/vscode-remote-release/issues/1380 and this question on StackExchange: https://superuser.com/questions/1146303/how-to-add-a-windows-path-to-the-windows-ubuntu-subsystem-path helped me the most. In the end, the solution was going to the ~/.profile file, add 'PATH=$PATH:/mnt/c/Program\ Files/Microsoft\ VS\ Code/bin' at the end. Still not quite sure why this PATH variable was not added when I installed VS CODE tho.

***

## Command Learnt
***

git clone
git status
git init
git log
git restore (--staged)
git commit (-m)
git add
git rm
git diff
***
