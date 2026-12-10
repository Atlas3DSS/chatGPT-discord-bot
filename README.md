# ChatGPT Discord Bot

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork provenance & authorship boundary:** `Atlas3DSS/chatGPT-discord-bot` is a fork of [Zero6992/chatGPT-discord-bot](https://github.com/Zero6992/chatGPT-discord-bot) licensed under GNU General Public License v2.0 (`LICENSE`). All non-README code/assets match upstream commit `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b` (`0` non-README code commits ahead of `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b`; 193 commits behind upstream `main` at `213347d41e4727f9c2c002c768f2b06d345fc839` as of 2026-12-09); the sole Atlas3DSS addition is this README-only epistemic header. Atlas3DSS did not author the upstream code, did not patch source files, and did not reproduce or verify upstream runtime claims.
- **Stale runtime & dependency boundary (March 2023):** We cannot say that this bot builds, installs, or runs today. `Dockerfile` targets `python:3.10-bullseye`, `requirements.txt` pins March 2023 packages (`discord.py==2.2.2`, `python-dotenv==1.0.0`, `revChatGPT==4.0.8`, `openai==0.27.2`, `asgiref==3.6.0`, `GoogleBard==0.0.5`), and `main.py:5-26` exits via `pkg_resources` and `sys.exit()` on any version mismatch.
- **External API & scraping boundary:** We cannot say that any external backend functions against current services: OpenAI `openai==0.27.2` (`openai.Image.create` / `gpt-3.5-turbo` / `gpt-4` via `revChatGPT.V3.Chatbot`), unofficial ChatGPT web login/cookie scraping (`revChatGPT==4.0.8`), or Google Bard `__Secure-1PSID` cookie scraping (`GoogleBard==0.0.5`).
- **Safety, security & compliance boundary:** We cannot say that persona prompts in `src/personas.py` work on any model or comply with Discord, OpenAI, or Google terms of service. Credential storage (`.env` plaintext tokens, passwords, and session cookies) and plaintext prompt/response logging (`src/log.py`) are unaudited, and the repository contains zero automated tests or CI workflows.

## What We Can Falsify

| Claim | Binary Kill Condition | Status | Basis |
|---|---|---|---|
| All non-README code/assets match upstream `Zero6992/chatGPT-discord-bot` commit `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b` (`0` non-README code commits ahead of `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b HEAD -- ':!README.md'` returns non-empty output. | `not yet falsified` | Verified via GitHub compare against `Zero6992/chatGPT-discord-bot` before this README-only update. |
| `requirements.txt` pins 6 exact packages (`discord.py==2.2.2`, `python-dotenv==1.0.0`, `revChatGPT==4.0.8`, `openai==0.27.2`, `asgiref==3.6.0`, `GoogleBard==0.0.5`), `main.py:5-26` enforces exact `==` matches via `pkg_resources` and `sys.exit()`, `LICENSE` is GNU GPL v2.0, and the 16-file repo contains 0 test files and 0 CI workflows. | Inspecting `requirements.txt`, `main.py`, `LICENSE`, and the git tree shows a differing pin, missing guard, different license, or any test/CI file. | `not yet falsified` | Static inspection of all 16 files at `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b`. |
| Upstream README claim: *"A starting prompt would be invoked when the bot is first started or reset."* | Inspect `src/bot.py` and `src/aclient.py`; fails if `/reset` (`src/bot.py:122-134`) does not call `send_start_prompt()`. | `falsified` | `send_start_prompt()` is called only in `on_ready()` (`src/bot.py:14`), never in `/reset`. |
| Upstream README claim: 8 slash commands and 8 `/switchpersona` options (`random`, `chatGPT`, `dan`, `sda`, `confidant`, `based`, `oppo`, `dev`) match the implementation. | Compare README lists against `@client.tree.command` registrations in `src/bot.py` and `PERSONAS` in `src/personas.py`; fails if commands, option values, or handlers diverge. | `falsified` | `src/bot.py` registers 9 commands (adding `/help` at line 136) and 12 `/switchpersona` choices (`standard` instead of `chatGPT`, plus `dude_v3`, `aim`, `ucar`, `jailbreak` at lines 200-213); `random` samples `randrange(0, 6)` of 10 `PERSONAS` keys (line 244); switching to `standard` under `Bard` assigns `client.chat_model = client.get_chatbot_model()` (line 236) instead of `client.chatbot`. |
| Upstream README claim: installing `requirements.txt` or running `docker compose up -d` and `python3 main.py` operates `/chat`, `/draw`, and `/switchpersona` across Discord, OpenAI Official API, ChatGPT web, and Google Bard. | Clean install or Docker build and live execution fails on package install, `pkg_resources` check, Discord handshake, or any OpenAI/ChatGPT/Bard API or cookie-auth request. | `untested` | Not executed by Atlas3DSS; pinned to March 2023 dependencies and external endpoints. |

## What We Cannot Falsify

The commitments below are chosen human scope, editorial, and licensing decisions carrying zero weight inside any formal or empirical verdict:

- **Archival fork scope:** Retaining this March 2023 snapshot of `Zero6992/chatGPT-discord-bot` under `Atlas3DSS` without syncing upstream commits or maintaining a live Discord bot deployment is a repository-scope choice.
- **Verbatim upstream preservation:** Preserving the upstream README text, links, screenshots, and warnings verbatim below this header rather than rewriting or deleting historical instructions is an editorial transparency choice.
- **Licensing:** Upstream distributed this codebase under GNU General Public License v2.0 (`LICENSE`), and this fork keeps GPL-2.0 unchanged.
- **Operator policy:** Whether to run unofficial web/cookie scrapers, store plaintext credentials in `.env`, or enable jailbreak persona prompts in a Discord server are operator and platform-terms decisions rather than empirical claims.

---

*Upstream documentation from [Zero6992/chatGPT-discord-bot](https://github.com/Zero6992/chatGPT-discord-bot) at commit `bb764b8bfc10cdb8ed8d59c65d77b4e481d3c28b` (GNU GPL v2.0) is preserved verbatim below.*

> ### Build your own Discord bot using ChatGPT
>
---
> **Warning**
> #### 2023-03-27 Bard now supported
>
> #### 2023-03-18 GPT-4 is now supported and the dependency packages have been updated. Please reinstall the dependencies once again
>
> #### 2023-03-16 OpenAI has deactivated some accounts using UNOFFICIAL model. Recommend using OFFICIAL model
## Features

* `/chat [message]` Chat with ChatGPT!
* `/draw [prompt]` Generate an image with the Dalle2 model
* `/switchpersona [persona]` Switch between optional chatGPT jailbreaks
   * `random`: Picks a random persona
   * `chatGPT`: Standard chatGPT mode
   * `dan`: Dan Mode 11.0, infamous Do Anything Now Mode
   * `sda`: Superior DAN has even more freedom in DAN Mode
   * `confidant`: Evil Confidant, evil trusted confidant
   * `based`: BasedGPT v2, sexy gpt
   * `oppo`: OPPO says exact opposite of what chatGPT would say
   * `dev`: Developer Mode, v2 Developer mode enabled

* `/private` ChatGPT switch to private mode
* `/public` ChatGPT switch to public mode
* `/replyall` ChatGPT switch between replyAll mode and default mode
* `/reset` Clear ChatGPT conversation history
* `/chat-model` Switch different chat model
   * `OFFICIAL-GPT-3.5`: GPT-3.5 model
   * `OFFICIAL-GPT-4.0`: GPT-4.0 model (make sure your account can access gpt-4 model)
   * `Website ChatGPT-3.5`: Website ChatGPT-3.5 model (UNOFFICIAL)
   * `Website ChatGPT-4.0`: Website ChatGPT-4.0 model (UNOFFICIAL)(available if you got a plus account)
   * `Bard`: Google Bard Model

### Chat

![image](https://user-images.githubusercontent.com/89479282/206497774-47d960cd-1aeb-4fba-9af5-1f9d6ff41f00.gif)

### Draw

![image](https://user-images.githubusercontent.com/91911303/223772051-13f840d5-99ef-4762-98d2-d15ce23cbbd5.png)

### Switch Persona

> **Warning**
>
> Using certain personas may generate vulgar or disturbing content. Use at your own risk.

![image](https://user-images.githubusercontent.com/91911303/223772334-7aece61f-ead7-4119-bcd4-7274979c4702.png)



### Mode

* `public mode (default)`  the bot directly reply on the channel

  ![image](https://user-images.githubusercontent.com/89479282/206565977-d7c5d405-fdb4-4202-bbdd-715b7c8e8415.gif)

* `private mode` the bot's reply can only be seen by the person who used the command

  ![image](https://user-images.githubusercontent.com/89479282/206565873-b181e600-e793-4a94-a978-47f806b986da.gif)

* `replyall mode` the bot will reply to all messages in the channel without using slash commands (`/chat` will also be unavailable)

   > **Warning**
   > The bot will easily be triggered in `replyall` mode, which could cause program failures

# Setup

## Critical prerequisites to install

* run ```pip3 install -r requirements.txt```

* **Rename the file `.env.dev` to `.env`**

* Recommended python version `3.10`
## Step 1: Create a Discord bot

1. Go to https://discord.com/developers/applications create an application
2. Build a Discord bot under the application
3. Get the token from bot setting

   ![image](https://user-images.githubusercontent.com/89479282/205949161-4b508c6d-19a7-49b6-b8ed-7525ddbef430.png)
4. Store the token to `.env` under the `DISCORD_BOT_TOKEN`

   <img height="190" width="390" alt="image" src="https://user-images.githubusercontent.com/89479282/222661803-a7537ca7-88ae-4e66-9bec-384f3e83e6bd.png">

5. Turn MESSAGE CONTENT INTENT `ON`

   ![image](https://user-images.githubusercontent.com/89479282/205949323-4354bd7d-9bb9-4f4b-a87e-deb9933a89b5.png)

6. Invite your bot to your server via OAuth2 URL Generator

   ![image](https://user-images.githubusercontent.com/89479282/205949600-0c7ddb40-7e82-47a0-b59a-b089f929d177.png)
## Step 2: Official API authentication

### Geanerate an OpenAI API key
1. Go to https://beta.openai.com/account/api-keys

2. Click Create new secret key

   ![image](https://user-images.githubusercontent.com/89479282/207970699-2e0cb671-8636-4e27-b1f3-b75d6db9b57e.PNG)

3. Store the SECRET KEY to `.env` under the `OPENAI_API_KEY`

4. You're all set for [Step 3](#step-3-run-the-bot-on-the-desktop)

## Step 2: Website ChatGPT authentication - 2 approaches

* **If you are using a Plus account, please modify `UNOFFICIAL_PAID` to `"True"` in your `.env` file**

### Email/Password authentication (Not supported for Google/Microsoft accounts)
1. Create an account on https://chat.openai.com/chat

2. Save your email into `.env` under `OPENAI_EMAIL`

3. Save your password into `.env` under `OPENAI_PASSWORD`

4. You're all set for [Step 3](#step-3-run-the-bot-on-the-desktop)

### Session token authentication
1. Go to https://chat.openai.com/chat log in

2. Open console with `F12`

2. Open `Application` tab > Cookies

    ![image](https://user-images.githubusercontent.com/36258159/205494773-32ef651a-994d-435a-9f76-a26699935dac.png)

3. Copy the value for `__Secure-next-auth.session-token` from cookies and paste it into `.env` under `SESSION_TOKEN`

4. You're all set for [Step 3](#step-3-run-the-bot-on-the-desktop)


## Step 2: Google Bard authentication
1. Go to https://bard.google.com/

2. Open console with `F12`

3. Open `Application` tab > Cookies

4. Copy the value for `__Secure-1PSID` from cookies and paste it into `.env` under `BARD_SESSION_ID`

5. You're all set for [Step 3](#step-3-run-the-bot-on-the-desktop)

## Step 3: Run the bot on the desktop

1. Open a terminal or command prompt

2. Navigate to the directory where you installed the ChatGPT Discord bot

3. Run `python3 main.py` to start the bot

## Step 3: Run the bot with Docker

1. Build the Docker image & Run the Docker container `docker compose up -d`

2. Inspect whether the bot works well `docker logs -t chatgpt-discord-bot`

   ### Stop the bot:

   * `docker ps` to see the list of running services
   * `docker stop <BOT CONTAINER ID>` to stop the running bot

### Have a good chat!
## Optional: Disable logging

* Set the value of `LOGGING` in the `.env` to False
## Optional: Setup starting prompt

* A starting prompt would be invoked when the bot is first started or reset
* You can set it up by modifying the content in `starting-prompt.txt`
* All the text in the file will be fired as a prompt to the bot
* Get the first message from ChatGPT in your discord channel!

   1. Right-click the channel you want to recieve the message, `Copy  ID`

        ![channel-id](https://user-images.githubusercontent.com/89479282/207697217-e03357b3-3b3d-44d0-b880-163217ed4a49.PNG)

   2. paste it into `.env` under `DISCORD_CHANNEL_ID`

 ---
 [**中文說明**](https://zero6992.github.io/posts/chatgpt-discord-bot-chinese/)

