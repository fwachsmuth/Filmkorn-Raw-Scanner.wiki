## What?
I most cases, you should just use the automatic pairing scripts coming with the repository. If you are not on a Mac though, run into problems or you are just interested in how things work, this should help you out.

### Caveat 
This definitely is not a 100% step-by-step guide that you can just follow blindly. I probably did not add all steps I used, and some steps might differ a bit for you. If you get stuck, don't give up, but try again, google your problem, poke around, or ask other people. This is all basic boot-strapping stuff in the linux world.

### Overview
The system uses `ssh` to communicate, with `rsync` on top of that for file transfer, which itself is controlled by `lsyncd`, an rsync wrapper that allows "local delete after sync". The ssh setup is 100% based on keys (except before keys are created and deployed). We do not use passphrases on the keys to avoid struggling with agents, and due to the limited scope of the keys. We also create two keypairs, since the "roles" they are used in vastly differ.

### Instructions
TBD. For now, read the shellscript. :)