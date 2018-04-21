If you never installed Lynx or Sapphire on your computer, or if you do not have this folder, please disregard this and simply install Sapphire and run it:

***
On Windows:

`C:\Users\<USER>\AppData\Roaming\eccoin`

***

On Linux:

`home/<USER>/.eccoin`

***

On Mac

`~/Library/Application Support/eccoin`

***

If you do have these folders, and if inside of them you have two folders called `blocks` and `chainstate`, then you need to do one of the following things:

**1) Resync from scratch**

This means deleting every file inside this folder except your **wallet.dat**. This is the most straightforward approach. Launch Sapphire once you have done that.

**2) Reindex**

Open the config file in that directory named `eccoin.conf` with a text editor, add `reindex=1` to the bottom of it, and save it. Then launch Sapphire. Once syncing reaches 100% you have to remove that line from the config file. Otherwise, it will reindex again. Also, note that you have to do this process in one go. You cannot restart Sapphire while doing it. Otherwise, again, it will start from 0%.