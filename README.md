# Live Chat App

A small Node.js/Express and Socket.IO application for real-time chat rooms.

## Features visible in the source

- Serves a browser client from public/.
- Lets a client join a named room with a display name.
- Broadcasts messages and join/leave notices to other room members.
- Includes a /myip endpoint that reports the connecting client's IP as seen by the server.

## Requirements

- Node.js
- npm

## Setup

~~~bash
npm install
npm start
~~~

The server uses PORT when configured and otherwise defaults to port 3000.

## Security and privacy

The inspected server does not include user authentication, room authorization, message persistence, or message moderation. Room names are not access controls. Add authentication, input limits, rate limiting, abuse reporting, and appropriate privacy notices before public deployment. The /myip endpoint exposes connection metadata to the browser client.

## Status

A minimal real-time chat prototype; test room isolation, reconnects, and mobile behavior before production use.
