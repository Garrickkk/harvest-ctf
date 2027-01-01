# harvest-ctf
harvest: flags picked from CTF challenges, with write-ups and proofs of concept showing how each was solved.

## Write-ups

### CyLab Security Academy (formerly picoCTF)

| Challenge | Category | How it was solved |
| --- | --- | --- |
| [UnforgottenBits](cylab-academy/forensics/unforgottenbits/README.md) | Forensics | Searched a disk image in Autopsy, cracked a steghide password with a generated wordlist and recovered a deleted key |
| [scrambled-bytes](cylab-academy/forensics/scrambled-bytes/README.md) | Forensics | Rebuilt a file sent one byte at a time over UDP by finding the sender's random seed |
| [Invisible WORDs](cylab-academy/forensics/invisible-words/README.md) | Forensics | Pulled a ZIP archive out of the unused bytes of a bitmap |
| [WebNet1](cylab-academy/forensics/webnet1/README.md) | Forensics | Decrypted HTTPS traffic in Wireshark and found the flag inside an image |
| [WebNet0](cylab-academy/forensics/webnet0/README.md) | Forensics | Decrypted HTTPS traffic with the server's private key and read a response header |

## License

My write-ups and scripts are under the [MIT](LICENSE) license, © 2026 Garrick Julianta Arihta. The
challenges, their files and any images taken from them belong to their authors.
