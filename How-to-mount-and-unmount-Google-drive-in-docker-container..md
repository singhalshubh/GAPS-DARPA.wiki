**Installation Steps** <br>
1. sudo apt-get install software-properties-common <br>
2. sudo add-apt-repository ppa:alessandro-strada/ppa <br>
3. sudo apt-get update <br>
4. sudo apt-get install google-drive-ocamlfuse <br>
5. mkdir ~/google-drive <br>
6. google-drive-ocamlfuse ~/google-drive, <br>
and sign in. <br>

**Copying the files/folder** <br>

Now, finally make the tar by using the command, sudo tar -czvf filename.tar.gz /path/to/dir1 <br>
And copy it in google drive.<br>

Error : ls: cannot access 'google-drive': Transport endpoint is not connected<br>
**UnMount :**
1. cd ~<br>
2. fusermount -u google-drive<br>
3. rm -rf google-drive<br>
4. Install again - If you have signed in one of the devices, you don't need authentication token again!