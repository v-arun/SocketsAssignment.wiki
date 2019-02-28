This assignment is designed to introduce you to socket programming. The assignment asks you to implement a program to download files using a traditional client/server approach (like HTTP) and then extend it to implement a peer-to-peer approach (like BitTorrent).

**Goal**: Your goal is to write a network program, referred to as the _client_, that downloads an image file from a server that we maintain. The client must implement two options:
Client/server option: Request the server for the entire file similar to HTTP.
Peer-to-peer option: Request the server for addresses of other peers that possess parts of the file, called blocks, and download these blocks from different peers.
Your client needs to download the image as fast as possible. Note that the first option will not yield the fastest download as the server  (as well as each of the individual peers) services requests at a constrained rate, so relying on only one server (or peer) to get the entire file is likely to yield a poor download rate.

The rest of this wiki specifies the [Protocol for the client/server option] (); [Protocol for the peer-to-peer option] (); [Design constraints, hints and suggestions] (Section 4); [Submission and auto-grading instructions] ().
