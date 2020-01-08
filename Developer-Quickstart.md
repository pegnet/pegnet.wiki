## Where to ask questions or get support.
  PegNet Discord chat: https://discord.gg/V6T7mCW

## How to make a Ticket
  Just open an Issue. 
  
  Development is tracked using [Github Project](https://github.com/pegnet/pegnet/projects/1)

## How to take a Ticket
  Find an issue in the github issues.
  Edit and assign yourself if nobody is working on it, and if it is a complex ticket, also discuss in discord.
  Assuming there is code involved (some tasks might not involve code), Create a branch for your code (either in your fork, or in the main repository) with a title that leads with PNT-XXX where XXX is the issue number.

## Create a pull request (PR)
  Name your pull request with the prefix of your branch, PNT-XXX
  Follow the prefix with a short description of the change

## How to get your PR Merged
  If your code is a modification of work ongoing in a branch, create a pull request against that branch
  If your code stands alone, create a pull request against the develop branch  
  Ask in discord for a code review (or ping an appropriate developer with a PM) to get prompt service.
  Otherwise just open a PR & wait for comments.

## Local Environment Setup Quickstart

This assumes you are familiar with the pegnet and factom stack. Please read the more thorough [start](https://github.com/pegnet/pegnet/wiki/Developer-Enviroment) if you are not.

Factom binaries

https://github.com/FactomProject/distribution/releases


```bash
# In first terminal
factomd --count=5 --net=alot+ --blktime=120 --enablenet=false --network=LOCAL # change blktime to whatever suits

# Second Terminal
factom-walletd

# Third Terminal
fa='factom-cli importaddress Fs3E9gV6DXsYzf7Fqx1fVBQPQXV695eP3k5XbmHEZVRLkMdD9qCK'
ec='factom-cli newecaddress'
factom-cli listaddresses # Verify addresses
factom-cli buyec $fa $ec 100000
factom-cli balance $ec # Verify Balance

# Fork Repo on github, clone your fork
git clone https://github.com/<USER>/pegnet

# Add main pegnet repo as a remote to keep in sync
cd pegnet
git remote add upstream https://github.com/pegnet/pegnet

git pull upstream develop

# Initialize the pegnet chain
cd initialization
go build
./initialization
```
