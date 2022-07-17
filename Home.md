# Welcome to the transcendence wiki!

## The project must:

### General
- Use [nestjs](https://nestjs.com)
- Have frontend built with a [Typescript](https://www.typescriptlang.org) Framework
- Use every library's lastest stable version
- Use a [PostgreSQL](https://www.postgresql.org) database and no other
- Use a [single page application](https://en.wikipedia.org/wiki/Single-page_application) with working *back* and *forward* browser buttons
- Work on the lastest stable Chrome, Firefox & Safari
- Not emit any [error](https://developer.mozilla.org/en-US/docs/Web/API/console/error) or [warning](https://developer.mozilla.org/en-US/docs/Web/API/console/warn)
- Launched by a single `$ docker-compose up --build`

### Security
- Encrypt **every** password
- Server must be safe from SQL injections
- Server-side verify user input and forms
- Credentials (API keys, etc..) must be in a gitignored `.env` file

### User Account
- Use [42's](https://api.intra.42.fr/apidoc) [OAuth](https://fr.wikipedia.org/wiki/OAuth) login system
- Provide each user:
  - A **unique** username
  - A replaceable default avatar
  - Optional [2-factor authentification](https://en.wikipedia.org/wiki/Multi-factor_authentication)
  - A [friend](https://en.wikipedia.org/wiki/Friendship)'s list
  - Stats (wins/losses, achievements...) *visible on user profile*
- Let users see friend's status
- A ranking system
- Have a **match history** visible by every user (with 1v1s, ladder,...)

### Chat
- Provide each user the ability to:
  - Create public/private channels
  - Send direct messages
  - Block users
  - Manage owned channels with:
    - An access password
    - Set users as administrators (who can ban and mute with timeout)
  - Invite people to play in chat
  - Access user profiles in chat

### Game
- Have live Pong games
- Have a **match making system** (queue)
- Rendered in 2D or 3D (potentially on [canvas](https://en.wikipedia.org/wiki/Canvas_element))
- Provide **customization options** (power-ups, maps...) **or** play [the original](https://en.wikipedia.org/wiki/Pong)
- Be [responsive](https://en.wikipedia.org/wiki/Responsive_web_design)
- Let users spectate live games