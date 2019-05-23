0. Pre-requisites
   1. Keep system up-to-date
      ```
      apt update
      apt upgrade
      ```

   1. Install *pip*
      > **NOTES:**
      > * Use **bootstrap** to properly install pip [1]
      > * Installation may require **sudo**
      ```
      curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
      python get-pip.py
      ```

1. Install Python 3 by issuing the following commands in a terminal,
```
sudo apt update
sudo apt install python3 python3-pip
```

2. Get the _```onshapepy```_ module,
```
pip3 install --upgrade pip
pip3 install onshapepy
```

3. Place the generated API keys in the user's home directory under _```.onshapepy```_
```
cd ~
nano .onshapepy
```
Then copy the API keys using the same format as in the Windows section.
