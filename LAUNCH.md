# $TOUCH launch checklist

Goal: someone clicks the website link on your pump.fun coin page and lands on the $TOUCH site, with the alien Prophet answering live and the Terminal running on real data.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The main $TOUCH site |
| `terminal.html` | The $TOUCH Terminal |
| `forest.jpg` | The background image |
| `netlify/functions/oracle.mjs` | The alien Prophet's brain (runs on Netlify, keeps your API key hidden) |
| `package.json`, `netlify.toml` | Tell Netlify how to run it. Don't delete them. |

## Step 1: Get a Claude API key (5 min)

1. Go to **platform.claude.com**, sign in and add a little credit (for example $20).
2. Open **API Keys** and click **Create key**. Copy it somewhere safe. It starts with `sk-ant-`.
3. In **Limits**, set a monthly spend limit (for example $50) so a bad day can never surprise you.

Never paste the key into `index.html` or anywhere on the site. It only goes into Netlify (step 3).

## Step 2: Put the files on GitHub (5 min, all in the browser)

1. Make a free account at **github.com**.
2. Click **New repository**, name it `touch-site` and click **Create**.
3. Click **uploading an existing file**. Drag in everything from this folder: the 3 site files, `package.json`, `netlify.toml`, `LAUNCH.md` and the whole `netlify` folder. Then click **Commit changes**.

## Step 3: Connect it to Netlify (5 min)

1. Go to **app.netlify.com** and sign up with your GitHub account.
2. Choose **Add new project**, then **Import an existing project**, then **GitHub**, then `touch-site`.
3. Leave the build settings as they are and click **Deploy**.
4. Open **Site configuration**, then **Environment variables**, then **Add a variable**:
   - Key `ANTHROPIC_API_KEY`, value: your key from step 1.
5. Open **Deploys** and choose **Trigger deploy**, then **Deploy site**, so the key takes effect.

You now have a live link like `https://touch-xyz.netlify.app`.

**Optional knobs.** Add these the same way as environment variables:
- `ORACLE_PER_HOUR` (default 15): questions per visitor per hour.
- `ORACLE_DAILY_CAP` (default 1500): questions per day for the whole site. When it's reached, the Prophet goes back to his scrolls until tomorrow.
- `ORACLE_MODEL` (default `claude-opus-5-5`): set it to `claude-haiku-5-5` to make each answer far cheaper.

## Step 4: Custom domain (optional, about $10/yr)

1. Buy a domain at Namecheap or Porkbun.
2. In Netlify, open **Domain management** and click **Add a domain**, then follow the DNS steps it shows. HTTPS turns on by itself within an hour.

## Step 5: Test it before launch (10 min)

Open your live link **on your phone** and check each of these:
- [ ] Tap the grass. The counter goes up.
- [ ] Ask the alien something. You get a fresh answer (not one of the scroll rants), with voice and subtitles.
- [ ] Open the Terminal, paste any Solana wallet and click Review. Trades load.
- [ ] Run a Token Check on any pump.fun coin. Results come in.
- [ ] The X button goes to your account.

If the alien only ever reads from his scrolls, the API key isn't set. Redo step 3, parts 4 and 5.

## Step 6: Launch on pump.fun

1. Before you create the coin, put your X link into `index.html`, in this line near the top of the second `<script>`:
   ```js
   const CFG = { ca: "", buy: "https://pump.fun", x: "https://x.com/YOURNAME" };
   ```
   On GitHub, open `index.html`, click the pencil icon, edit the line and click **Commit**. Netlify updates the site within about a minute.
2. When you create the coin on pump.fun, paste your site link (the Netlify or custom-domain link) into the **Website** field. Fill in your X link too.
3. **Right after launch**, copy the contract address. Edit the same `CFG` line again: put the CA in `ca`, and your coin's pump.fun page in `buy`. Commit. Within about a minute the site shows the real CA with a working Copy button, and every Buy button goes straight to your coin.

## What it costs

- Netlify: free. The free plan easily handles a busy launch day.
- Claude API: on Opus 5.5 each Prophet answer costs a fraction of a cent to about 1 cent. With the default daily cap of 1,500 questions, the worst case is roughly $10–15 a day. On Haiku 5.5 it's about 20 times cheaper.
