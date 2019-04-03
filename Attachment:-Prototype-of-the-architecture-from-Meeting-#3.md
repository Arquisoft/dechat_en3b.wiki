In Meeting 3 (#3) we discussed how to _actually_ start implementing parts of the application and, after discussing and finding the problems from the original model I came up with, we ended up with the following:

![architecture](https://user-images.githubusercontent.com/27410545/52874172-18d16980-3151-11e9-8426-05daa76a8b6f.png)

Not really pretty, but as a draft, the application _does_ what it's supposed to. Let me explain with a bit more detail the schema, for clarifying future references in the documentation or similar:
* Users can use the app from either their web browser (the app would be stored in a web server) or from an executable in their computer. Any of these possibilities require access to internet to work.
* WebRTC is in charge of synchronizing the information through requests to the PODs.
* PODs link their data to each other through the DeChat interface, and the data can be accessed through these links or directly.

Problems:
* Things get out of hand when many PODs are involved in a POD network, as travelling through the POD links is clunky and expensive performance-wise. This is a clear problem of scalability that will probably make us change to other architecture.
