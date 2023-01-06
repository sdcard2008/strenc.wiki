### **Using the CLI**

> `strenc -h` : Get the help text

> `strenc -k [key]` : Fetch value of a key from keys.json

> `strenc -change [key]` : Change value of a key

> `strenc -genpath [path]` : Specify where keys.json will be generated

> `strenc -type [type]` : Type of key generation to be used. Either **manual** or **random**. Should be used with `strenc -genpath`

> `strenc -path [path]` : Specify where keys.json is located. Used with commands that requires the keys.json file.

> `strenc -config [configtype]` : Set up a config file or change a setting. Format when changing a setting : [SECTION/SETTING]

> `strenc -encfile [filepath]` : Encode a .txt file.

> `strenc -decfile [filepath]` : Decode a .txt file.

> `strenc -folds [folds]` : Specify how many times the encoding process should repeat. Must be used with `-encfile` or `-decfile`

> `strenc -clen [chunklength]` : Specify the length of keys. Wont work without `-genpath`

> `strenc -val [val]` : Get key from value

> `strenc -s [seed]` : Use a seed instead of a file. Example : `strenc -encfile test.txt -s 029370372@10 -folds 10`. Input format for seed is : [seed@chunk-length].
> `strenc -v` : Shows installed version of strenc

> `strenc -copy` : Shows a copy keys.json