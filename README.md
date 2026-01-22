# SSH Key-Based Access with Multiple Keys

## Overview

This project demonstrates how to configure **multiple SSH key pairs** for secure access to a Linux server and how to use **SSH aliases** for simplified connections.

The goal is to:
- Create two SSH key pairs
- Add both public keys to the server
- Connect using either key
- Use `~/.ssh/config` for easy access
- Authenticate **only with SSH keys**


## Prerequisites

- Windows (PowerShell)
- OpenSSH client installed
- Linux server with SSH enabled
- User account on the server (non-root)
- Bridge Network on Server enabled 

## 1. Generate SSH Key Pairs

Two ED25519 key pairs were generated locally using the following commands on windows Powershell:

ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_key1 -C "devops-key-1"

After executing this command I was asked to  "Enter passphrase (empty for no passphrase):" and "Enter same passphrase again:"  I just pressed the Enter key for both.

These key were then generated :
~\.ssh\id_ed25519_key1.
~\.ssh\id_ed25519_key1.pub

ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_key2 -C "devops-key-2"

After executing this command I was asked to  "Enter passphrase (empty for no passphrase):" and "Enter same passphrase again:"  I just pressed the Enter key for both.

These key were then generated :
~\.ssh\id_ed25519_key2.
~\.ssh\id_ed25519_key.pub


## 2. Add Public Keys to the Server

Each public keys were added to the Server's authorized_keys file using the commands:

type $env:USERPROFILE\.ssh\id_ed25519_key1.pub | ssh username@ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"


type $env:USERPROFILE\.ssh\id_ed25519_key2.pub | ssh username@ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

## 3. Test Connecting with both Keys

We will test our Key authentification using this commands:

### Test key 1

ssh -i $env:USERPROFILE\.ssh\id_ed25519_key1. | ssh username@ip 

### Test key 2

ssh -i $env:USERPROFILE\.ssh\id_ed25519_key1. | ssh username@ip 


## 4. Configure ~/.ssh/config for Alias Authentifications

Creste a config file 

notepad $env:USERPROFILE\.ssh\config

and paste this text there:

Host devops-key1
  HostName 192.X.X.X(Write your ip address here)
  User klausdevops
  IdentityFile ~/.ssh/id_ed25519_key1

Host devops-key2
  HostName 192.X.X.X(Write your ip address here)
  User klausdevops
  IdentityFile ~/.ssh/id_ed25519_key2


### Connection using aliases

To connect to your server on powershell using aliases use the command 

ssh devops-key1   

to connect using the first(devops-key1) ssh key

or 
 
ssh devops-key2

to connect using the second(devops-key2) ssh key
