The develop task will launch a local web server for you.

## URL

This should launch in your default browser automatically, but if not then the URL should be: [http://localhost:3000/](http://localhost:3000/)


## Server capabilities

This server will static assets such as HTML, JS, CSS, images, audio and fonts. It does **not** have capability for processing server-side scripts such as PHP - for that you will want to use something like [MAMP](https://www.mamp.info/en/)


## Live reloading and syncing

When you change files in your "src" folder, the pages served from this browser will automatically reload. They are also synced between multiples instances (for example, opening the same page in multiple browsers and scrolling/clicking in one will result in the same action being mirrored in all others).


## External access

If you want to access your local server from outwith your machine (e.g. on a mobile device) then you will need to use the IP address of your machine. If you look in the console when you first launched the "develop" task, it should tell you IP/URL to use. Alternatively you can run this command in the command line:

```
ipconfig
```

And look at the IP address next to the first instance of "IPv4 Address". Append this IP address with the port :3000 and paste into your browser. For example: [http://10.50.9.47:3000](http://10.50.9.47:3000)

