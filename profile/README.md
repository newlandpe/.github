<p align="center">
  <img src="https://raw.githubusercontent.com/newlandpe/.github/main/profile/assets/banner.png" alt="NewLand Games: open-source plugins for Minecraft Bedrock Edition servers" width="100%">
</p>

## About Us

NewLand Games is a community-driven project developing advanced solutions for Minecraft: Bedrock Edition servers since 2021. We create, maintain, and share open-source plugins that improve gameplay, server management, and security for both players and server owners.

## Our Work

- Developing gameplay plugins that add new mechanics to Minecraft: Bedrock Edition servers.
- Protecting player accounts with centralized authentication, two-factor verification, and CAPTCHA challenges.
- Connecting player accounts with external platforms such as Telegram, Discord, and NamelessMC.
- Building `xauthd`, a standalone identity daemon with OAuth 2.0 and OpenID Connect support.
- Providing APIs and libraries for developers to build upon.
- Sharing open-source plugins and knowledge with server owners worldwide.

## Core Projects

### Authentication & Security
- [**XAuth**](https://github.com/xauth-ecosystem/XAuth)  
  A modern, extensible authentication plugin for PocketMine-MP with two-factor authentication and advanced security features. An active fork of [LuthMC's XAuth](https://github.com/LuthMC/XAuth).

- [**CaptchaLogin**](https://github.com/xauth-ecosystem/CaptchaLogin)  
  Adds an extra layer of verification using CAPTCHA challenges to prevent automated attacks and enhance account security.

- [**BindingManager**](https://github.com/newlandpe/BindingManager)  
  Binds player accounts to Telegram, providing secure authentication, notification delivery, and an extensible API for integration with other plugins.

### Identity Federation
- [**XAuthConnect**](https://github.com/xauth-ecosystem/XAuthConnect)  
  OAuth2 server with OpenID Connect implementation that runs directly on your game server. Enables server owners to connect custom platforms and services with player accounts through industry-standard authentication protocols.

### Gameplay
- [**AdvancedInventory**](https://github.com/newlandpe/AdvancedInventory)  
  Customize inventory separation based on game modes and enjoy improved gameplay experiences.

### Supporting Tools & Libraries
- [**League OAuth2 Integration**](https://github.com/xauth-ecosystem/oauth2-xauthconnect)  
  Custom OAuth2 client library built on top of [thephpleague/oauth2-client](https://github.com/thephpleague/oauth2-client), designed specifically for integrating with XAuthConnect's OAuth2 server.

- [**Demo Client**](https://github.com/xauth-ecosystem/xauthconnect-php-demo-client)  
  Reference implementation showcasing how to integrate with XAuthConnect using the League library.

- [**Discord Role Bot**](https://github.com/xauth-ecosystem/discord-xauth-integration)  
  JavaScript-based Discord bot for automatic role assignment based on linked Minecraft accounts.

- [**NamelessMC Module**](https://github.com/xauth-ecosystem/namelessmc-xauthconnect-module)  
  Forum integration module that adds "Sign in with XAuthConnect" functionality to NamelessMC websites.

## Contact

We welcome contributions and suggestions from developers and server administrators! Explore our repositories, open an issue or pull request in the relevant repository, or email us at [hello@fyennyi.pp.ua](mailto:hello@fyennyi.pp.ua) for questions, feature requests, or support.
