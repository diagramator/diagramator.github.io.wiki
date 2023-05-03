To make it possible the remote load of js and yaml, they should be in some cdn like

- https://cdn.jsdelivr.net/gh/

## How to create the url of diagram

As an example, if you have:

- github repository : `https://github.com/jane/my-arch-diagrams`
- diagram called: `networking_vpn` with the required [conventions](https://github.com/diagramator/diagramator.github.io/wiki/Folder-file-and-name-conventions)
- git tag: `v1.0.5`

The cdn url would be:

`https://cdn.jsdelivr.net/gh/jane/my-arch-diagram@v1.0.5/diagrams/networking_vpn`

Validate it adding **dist** at the end and opening in a web browser

![image](https://user-images.githubusercontent.com/3322836/236029472-cceac123-ca31-49e3-bcf1-7a70a26fc2df.png)

This url should be sent as pull request to the [official repository](https://github.com/diagramator/diagramator.github.io/issues) if you wan to share your diagram