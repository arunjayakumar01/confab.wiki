Using Confab with your real account takes about ten minutes.

## What you need

- A Google Workspace Business or Enterprise organisation
- A Google Cloud project inside that organisation, which you control
- Admin rights to set up its consent screen and Chat API settings
- The `gcloud` command line tool

Because the project is inside your organisation, the consent screen can be Internal. That means no Google verification and no scope registration.

## 1. Run the setup script

```bash
make gcp-setup PROJECT=my-project ACCOUNT=you@your-org
```

The script signs in to gcloud, creates the project if it is missing, enables the APIs, and creates the consent screen, the Pub/Sub topic and subscription, and a service account for the relay. It writes `.env.real` with the project and key path filled in. It is safe to run again after a failure.

## 2. Create the OAuth client

Google has no API for this page, so the script prints a direct link. Create a client of type **Desktop app**, then paste its ID and secret into `.env.real`:

```
PRISM_CLIENT_ID=
PRISM_CLIENT_SECRET=
```

`.env.real` is git-ignored. Keep it out of commits and chat messages.

## 3. Configure the Chat API

On the **Google Chat API, Configuration** page, set the app name, avatar URL and description, and turn interactive features off. Without this, sending a message and creating an event subscription return a 403 error, even though reads work.

## 4. Enable the optional APIs

Some features need their own API enabled in the project:

| Feature | API |
| --- | --- |
| Huddles | Google Meet REST API |
| Calendar | Google Calendar API |
| Todos | Google Tasks API |
| Notes | Google Drive API |

## 5. Run it

In one terminal:

```bash
make relay-real
```

In another:

```bash
make desktop-real
```

Google's consent page opens in your browser. After you sign in, the relay log shows `subscription created`. A message sent from Google Chat on the web should then appear in Confab within a second or two.

## What leaves your machine

Your tokens are stored on your machine. The app sends your access token to the relay you run, which uses it to check with Google who you are and which spaces you belong to. There is no Confab-hosted server.

Having trouble? See [[Troubleshooting]].
