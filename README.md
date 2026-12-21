# Reddit in Docker Sandboxes

Open https://old.reddit.com/ in sandbox Chromium for the compact layout. For a particular community, use a URL like https://old.reddit.com/r/docker/. You can switch between Old Reddit and https://www.reddit.com/ in the same profile without changing your account preferences.

## Start a sandbox

With Docker Sandboxes and Display support, run one of these commands from this checkout.

**Reddit sign-in or public browsing**

```sh
sbx env run .
```

**Continue with Google**

```sh
sbx env run . google.yaml
```

For Google, open https://www.reddit.com/login/ in sandbox Chromium and choose **Continue with Google** with the account linked to Reddit. After signing in, open https://old.reddit.com/ in the same window. If the classic site is unavailable, use https://www.reddit.com/.

Repeat the same command to return to the same sandbox. The two examples use separate profiles. A saved session can expire.

## What the kit adds

The [Reddit kit](reddit/reddit.yaml) adds HTTPS access to specific Reddit hosts for the two layouts, sign-in, styles and images. The [Google overlay](google.yaml) adds the Google sign-in kit. Neither removes existing network permissions. All sandbox processes share network access.

Both examples use Shared browsing. The agent can use DevTools to read and interact with pages in the same Chromium window, including signed-in pages. The agent still has shell access to the profile. See [Reddit’s Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy) for approval requirements for automation.

## Test with advanced automation

The advanced overlay gives the agent DevTools access to a separate Chromium profile with a detachable window. Run these commands from this checkout to show the window for sign-in and attach to Codex.

```sh
sbx env run --detach . google.yaml advanced.yaml
sbx exec reddit-old-google-advanced sbx-chrome automation
sbx exec reddit-old-google-advanced sbx-chrome show
sbx run --name reddit-old-google-advanced
```

## Check connectivity

In a second terminal on your computer, use the commands below for the Google example. For the base example, replace `reddit-google-shared` with `reddit-shared`.

```sh
sbx policy check network --sandbox reddit-google-shared old.reddit.com:443
sbx policy log reddit-google-shared --type network
```

A policy allow decision means the sandbox permits the connection. Reddit can still reject the request.
