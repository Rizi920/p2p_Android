# p2p_Android: Peer-to-Peer Chat, Voice Call and File Transfer

An Android app (Java, 2018) that lets two phones on the same Wi-Fi network **chat, make a voice call and send
files directly to each other**, with no server in between. It has a desktop counterpart:
[p2p_Desktop](https://github.com/Rizi920/p2p_Desktop).

## Features

- Connect to a peer by IP address on the local network
- Text chat over a TCP socket
- File transfer over a dedicated socket, with a file picker
- Real-time voice call over RTP (`android.net.rtp`)
- Incoming call screen and a received-messages view

## How it works

`ClientAndServerThread` opens separate server sockets for chat, file transfer and calls, so each kind of traffic
runs on its own connection and thread. Voice calls use Android's RTP stack (`AudioStream` and `AudioGroup`).

## Tech stack

Java · Android SDK · `java.net` sockets (TCP) · `android.net.rtp` · multithreading

## Getting started

1. Clone the repository and open the project folder in Android Studio.
2. Let Android Studio sync Gradle. The project was written in 2019 against Android Gradle Plugin 3.x and the
   Support Library, so Android Studio may offer to upgrade the Gradle wrapper and plugin; accept the
   suggested upgrades if the sync fails on a recent IDE.
3. Run the `app` configuration on an emulator or device.

Both devices must be on the same network. Grant the microphone and storage permissions when asked.

## License

[MIT](LICENSE)
