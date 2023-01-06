After installing strenc , the first thing to do is create a keys.json file.This file basically contains all the information needed for the encoding and decoding process.
## Generate keys.json
`strenc -genpath [path] -type [manual/random]`
> Option Chunk length : Specify the length of each key 

> Option `-type manual` : Manually set every key

> Option `-type random` : Generates keys for you 

## Debug
`strenc -config [setup/settings]` (Run at same directory as keys.json)

> Option `-config setup` : Set up a basic config file

> Option `-config [settings]` : Change a specific setting. Should be in this format - [SECTION/setting]

This will create a file called strenconf.ini containing a few options.One of them is for showing log. Enable it for log messages