* Server URL
  * `https://xxx/tfs/defaultcollection`

* Custom Browser Exe
  * `C:\Program Files (x86)\Microsoft\Edge Dev\Application\\msedge.exe`

* Browser Argument
  * `--profile-directory="Profile XXX" --new-window`
  * This way it opens in a new window and uses a dedicated profile (Profile XXX), which was created specifically for working with TFS.

* Visual Studio Exe
  * `C:\Program Files\Microsoft Visual Studio\18\Professional\Common7\IDE\devenv.exe`

* Visual Studio Argument
  * `"c:\_tfs_magic\tfs\%ProjectName%\%ProjectName%.slnx"`
  * It is recommended to use [tfs_magic](Handling-Code-Reviews-(CR)-in-Visual-Studio-with-TFVC-(tfs_magic))