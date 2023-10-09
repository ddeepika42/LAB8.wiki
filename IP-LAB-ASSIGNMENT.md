### 1. Download the BitTorrent software from the given link https://www.bittorrent.com/
![WhatsApp Image 2023-10-09 at 10 59 14 PM](https://github.com/ddeepika42/LAB8/assets/59677495/023f4ca7-03d2-4a1a-a2ea-2f78fdc0e270)

### 2. Then download any one Torrent file and then save it on your device.
![WhatsApp Image 2023-10-09 at 11 01 07 PM](https://github.com/ddeepika42/LAB8/assets/59677495/e1a55e51-f1c8-4825-a71e-1b19855fa085)

### 3. Open Wireshark in the background by choosing the appropriate interface.
![WhatsApp Image 2023-10-09 at 11 05 16 PM](https://github.com/ddeepika42/LAB8/assets/59677495/2d8dd6b9-64c0-4712-bc2f-f56ecf854103)

### 4. Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the following questions:
![WhatsApp Image 2023-10-09 at 11 27 37 PM (1)](https://github.com/ddeepika42/LAB8/assets/59677495/72a2fa45-2611-4f3c-ae22-9e9966430d49)

* We can see that we have downloaded about 20% of the file. Give a detailed study about the working of BitTorrent in your downloading scenario. BitTorrent - is a peer-to-peer (P2P) file sharing protocol which allows users to download a piece of a large file and seed it(allow other users to download).Working of BitTorrent The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

* Working of BitTorrent.

The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

* Protocol Level Analysis.

Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. Keep-Alive: Empty message sent to maintain the connection.
* * Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to
specific peers.
* * Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has.
* * Have: Sent when a peer has downloaded a specific piece.
* * Bitfield: Indicates which pieces a peer has.
* * Request: Sent to request a specific piece from another peer.
* * Piece: Contains a piece of the file requested by another peer.
* * Cancel: Sent to cancel a request previously made.
* * Port: Sent by a peer to inform about its listening port for incoming connections.

###  Tracker’s status.
![WhatsApp Image 2023-10-09 at 11 32 08 PM](https://github.com/ddeepika42/LAB8/assets/59677495/a6c343e8-df4b-44a8-8da8-9241b0e86c11)

### DHT status.
![WhatsApp Image 2023-10-09 at 11 33 34 PM](https://github.com/ddeepika42/LAB8/assets/59677495/fe13829d-301b-488c-90b4-389ae12fc314)

###  Identify other peers involved in the communication.
![image](https://github.com/ddeepika42/LAB8/assets/59677495/c1bd9e68-9704-442f-aa1b-d3950583a8a0)

###  Try to identify the name of the file downloaded.
![image](https://github.com/ddeepika42/LAB8/assets/59677495/d4b137bb-543a-4f04-a8a2-2bbf44f7b121)

###  In the HTTP filter, we can filter out 200-OK responses and see the data of the website
![WhatsApp Image 2023-10-09 at 11 42 39 PM](https://github.com/ddeepika42/LAB8/assets/59677495/c60c06d0-ffe0-4b8c-82de-47ac08f07eaa)

* We can also see metadata of the file being transferred in the form of hash in the UDP filter

### 5. Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.
![image](https://github.com/ddeepika42/LAB8/assets/59677495/d82297ac-648b-4fcc-9bcb-9fe4b400c13c)
![image](https://github.com/ddeepika42/LAB8/assets/59677495/b58d1ef6-38ae-4ae6-93f8-8f718fe458a7)

ANS - To export - We can use the filter "bittorrent" and select all packets and export the selected packets

### 6. After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic.

* Downloading - Downloading involves more varied requests for different pieces of the file.
It involves many request from each pieces of the file.
* Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is
usually more consistent.