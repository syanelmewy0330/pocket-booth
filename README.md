# Pocket Booth

A photo booth that runs in the browser: live camera with filters, a 4-photo strip or single shot, draggable stickers, a caption, frame colours, and PNG download. Works on phones and computers. Everything happens on the device; no photos are uploaded anywhere.

It is one file, `index.html`, with no build step.

## Put it on Render

1. Make a new GitHub repository and upload `index.html` (and this README) to it.
2. On Render, choose **New > Static Site** and connect that repository.
3. Settings:
   - Build command: leave empty
   - Publish directory: `.`
4. Click **Create Static Site**. Render gives you an `https://…onrender.com` address.

The camera only works on `https://` addresses (or `localhost`), and Render serves over HTTPS automatically, so it works out of the box. Each push to the repository redeploys the site.

## Try it on your computer first

Double-click `index.html` to open it in Chrome or Edge. The camera works there too. Safari may ask you to serve it instead: run `python3 -m http.server` in this folder and open http://localhost:8000.
