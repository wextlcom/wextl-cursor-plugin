---
name: connect-app
description: "Connect an app to WEXTL through a sign-in link, without any secret in the chat."
---

# Connect an app

Connect <app> to WEXTL.
1. search_catalog for <app>. Use the connection marked recommended; if it needs a developer app, say so first and offer an easier one when listed.
2. create_credential. Give the person the link and relay its userMessage word for word. Ask them to tell you when they are done.
3. Wait with get_setup_status (waitSeconds up to 50) until its connectRequests shows the link connected, then verify_credential.
4. If verify_credential fails, give the person the link it returns (or who to ask).
Apps are connected only through the link create_credential returns: the person opens it and signs in, or pastes the key on that WEXTL page. Never ask for a password, key or token in the chat and never put one in a tool call.
