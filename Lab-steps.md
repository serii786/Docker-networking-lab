# Lab Steps

## Step 1: Default Bridge
Ali aur Sara container banaye, IP check kiya, ping kiya.

## Step 2: Custom Network
home aur office network banaye.
Ali, Sara ko home me dala, Bilal ko office me dala.
Ali se Sara ping ho gaya, Bilal nahi hua.

## Step 3: Connect Network
docker network connect office ali
Is ke baad Ali se Bilal bhi ping ho gaya.

## Step 4: Host Network
host-test container banaya, Kali se IP match kiya.
Python server 8080 port par chalaya.
