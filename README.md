<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/65ebed5a-ceb7-4029-8c7f-185313c12ab6" />

# Mark32

### An ultrasonic text modem that runs in a single web page.

Mark32 lets ordinary phones and computers exchange short messages through their speakers and microphones—without Wi-Fi, mobile data, pairing, accounts, native apps, or any network connection at all.

Open the page on two devices. Grant microphone access. Press Send.

One device emits a rapidly rotating field of mostly inaudible tones. The other reconstructs indexed fragments as they arrive, tolerates missed and out-of-order frames, and confirms the completed message with a CRC.

It is slow. It is stubborn. It works on ridiculous hardware.

Mark32 has successfully carried CRC-valid text between bargain Android phones, from a 16-year-old ThinkPad to a phone several feet away, and through cheap Bluetooth headphones acting as a remotely positioned ultrasonic transmitter.

The interface turns the invisible link into something you can actually use:

* live signal-strength heat field
* messages assembled in real time
* visible success and failure history
* out-of-order reconstruction
* CRC verification
* immediate stop control
* audible and ultrasonic operating bands
* shared modem, scope, calibration, and laboratory views

There is no server behind it. No device discovery. No handshake with somebody else’s kingdom.

Just a web page, a speaker, a microphone, and sound carrying the mail.

> UDP under a strobe light on a carousel.

## Why?

Because two nearby computers should be able to exchange a small piece of text without asking permission from the Internet.

Because a browser page can be an application.

Because sometimes the most ridiculous possible transport is also the most understandable one.

And because if we invite ridicule and still deliver the mail, the mail has been delivered.

## Try it here:
https://thesepeoplearenotyourfriends.github.io/mark32/
