Deploying a new version of the package
--------------------------------------

1. Update `history.rst`
2. find and replace the version number everywhere except for `history.rst`
3. git commit -a -m 'v<version number>'
4. git tag -a '<version number>' -m '<version number>'
5. git push origin HEAD --follow-tags
