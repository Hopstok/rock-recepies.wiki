# Front-end development

## Local

- Clone repo from github
- run `npm i` to install external packages
- run `ng serve` or `npm run start` to start application and listen it on port 4200

### Test on a external device

The device needs to use the same internet connection.

- run `ng serve --port=0.0.0.0`
- find your ip (`ifconfig` on MacOS)
- open a browser in the device and text `<your-ip-address>:4200` into url