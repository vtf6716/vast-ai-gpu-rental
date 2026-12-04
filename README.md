# How to Rent GPU on Vast.ai: What's the Minimum Deposit, Why Stop and Delete Bill Differently, and Why RTX 50-Series Cards Don't Always Show Up (Full Walkthrough + Cost Table)

Renting a GPU on Vast.ai takes about ten minutes of setup: create an account, click the verification link in your inbox, add credit (the minimum is $5), pick a template, filter the search page down to the card you want, and press Rent. Two things trip up first-timers more than anything else in that list. The disk size you choose when you create an instance can never be changed afterwards, and the Stop button only pauses GPU billing while storage charges keep running until you Delete the instance.

Everything below follows the actual console flow, including the parts the official Quickstart mentions in a single line and most tutorials skip entirely: the Jupyter certificate problem on macOS, what happens when your balance hits zero, and the CUDA 12.8 requirement that decides whether an RTX 5090 even appears in your search results.

> **Quick pick:** most first rentals are one card on demand, a template with the `[Automatic]` version tag, and a $5 top-up. No commitment, no reserved contract, no team setup.
> 👉 [Browse rentable GPUs and start your first instance](https://cloud.vast.ai/create/?ref_id=893641)

## Vast.ai doesn't sell plans, it sells offers

There is no Starter tier or Pro tier to compare. Vast.ai is a marketplace: independent hosts list machines, each listing carries its own specs, hourly rate and maximum rental length, and you rent that specific offer on its current terms. Because of that, the useful table isn't a plan comparison but a breakdown of the three ways money leaves your account.

| Option | What it is | Price | Billing & commitment | Where to start |
| --- | --- | --- | --- | --- |
| On-demand instance | A single offer rented at the host's listed hourly rate | Set per listing and shown on the offer card; no fixed price list exists | Runs until you stop or delete it; no minimum term | [Search live offers](https://cloud.vast.ai/create/?ref_id=893641) |
| Reserved instance | A prepaid commitment on a machine for long-running work | Prepaid, up to 50% below the on-demand rate | Any on-demand instance can be converted to reserved at any time, which drops the hourly rate | [Open the console to reserve or convert](https://cloud.vast.ai/?ref_id=893641) |
| Storage | The disk attached to your instance, billed apart from GPU time | Charged separately from compute | Keeps accruing after Stop; ends only on Delete | [Create an instance and set disk size](https://cloud.vast.ai/create/?ref_id=893641) |

Two practical consequences follow. First, any hourly figure you read elsewhere is a snapshot, because hosts set their own prices and offers appear and disappear. Second, the storage line is the one that surprises people, and it's covered in detail further down.

## Step 1: Create the account and add credit

Email verification is a hard gate, not a suggestion. Until you click the link in the verification email, you cannot rent a machine or create a team. If the mail doesn't arrive, go to **Settings → Resend Verification Email** and check your spam folder.

Credit comes next, on the Billing page. The minimum deposit is **$5**, and the accepted methods are credit card, BitPay and Crypto.com. Autobilling, the feature that tops your balance up automatically, works with credit cards only. Your remaining balance sits in the top right corner of the dashboard, which is the number to glance at before starting anything long.

## Step 2: Set up the way you'll connect

Decide now whether you're connecting over SSH or through Jupyter, because each needs preparation before the instance exists.

**SSH:** generate a key pair on your own machine and upload the **public** key on the Keys page or in account settings. Only the public half goes to Vast.ai.

👉 [Open the Keys page and paste your public key](https://cloud.vast.ai/manage-keys/?ref_id=893641)

**Jupyter:** download and install the TLS certificate Vast.ai provides. Skipping this has different consequences depending on your operating system, and this is where macOS users get stuck:

- **Windows / Linux:** the browser shows "Your connection is not private" every single time. You can click **Advanced → Proceed** and get in anyway.
- **macOS:** the browser blocks the Jupyter connection outright. You have to install the certificate and trust it in **Keychain Access** before you can connect at all.

Install it once and the warning is gone permanently on any platform.

## Step 3: Pick a template, then find a machine

Templates are prebuilt environments (PyTorch, TensorFlow, ComfyUI and others) or your own custom images. Pick one first, then go to the Search page and filter by GPU type, GPU count, RAM, CPU, network speed and price.

The decision you cannot undo happens right here. **Disk size is fixed at creation.** If you underestimate and run out of space, the fix is to build a new instance with a larger disk and move your data over. The official advice is to allocate a bit more than you think you need, and it's worth following literally: a few extra GB costs far less than rebuilding an instance halfway through a fine-tune.

👉 [Compare prebuilt templates before you choose an image](https://cloud.vast.ai/templates/?ref_id=893641)

When a matching offer looks right, click **Rent**.

## Step 4: Wait for the instance to start

Startup time depends entirely on the image. A cached image launches quickly. A fresh pull can take **10 to 60 minutes**, which is normal and not a sign that something broke. Watch the instance status for progress, then hit **Open** to connect with the method you prepared in step 2.

## Step 5: Stop or Delete, and know the difference

**Stop** pauses GPU billing. Storage charges continue. An instance that has been stopped for a week is still costing you money every hour it sits there.

**Delete** ends all charges. Move any data you need off the instance first, because deletion takes the disk with it.

That distinction is the single most expensive misunderstanding in GPU rental. "I stopped it, so it's free" is wrong by design, not by bug.

## Where the money actually goes

Three mechanisms determine whether a $5 balance lasts an afternoon or a month.

**Storage after Stop.** Covered above, and it compounds with every instance you leave lying around. If you're done with a machine, delete it.

**The zero-balance auto-stop.** When your balance reaches zero, running instances stop automatically. That protects you from going negative, but it also means a training run can be interrupted mid-epoch if you weren't watching. The official fix has two parts, and they're meant to be used together: enable **autobilling** on the Billing page with an auto-charge threshold set slightly **above** your average daily spend, then set a **low-balance email alert** at a slightly lower threshold. The second one exists to tell you when the first one fails, for example because a card expired.

👉 [Top up and configure autobilling from the console](https://cloud.vast.ai/?ref_id=893641)

**Disk size.** Fixed at creation, billed continuously, and impossible to shrink later. Over-allocate once rather than rebuild twice.

## RTX 50-series and Blackwell cards: the CUDA 12.8 rule

If the RTX 5090 you wanted doesn't appear in your search results, that's the template filter doing its job. Blackwell-generation GPUs (which includes the RTX 5 series) don't have the backwards compatibility of earlier Nvidia cards, so a template and its Docker image must be built for **CUDA 12.8 and PyTorch 2.7 or newer** to work with them. Templates known to be compatible show these cards in the offer listing automatically; incompatible templates exclude them from the results entirely.

Three rules keep you out of trouble:

1. **Use a template with the `[Automatic]` version tag.** That's the default, and it pulls the most recent supported Docker image, which covers the widest range of GPUs.
2. **Don't change the Docker image.** The docs are explicit about this: switching to an incompatible image can cost you 50-series support.
3. **If you bring your own image, build it on CUDA 12.8** and test it on a compatible card first.

To check what a template is actually running, click the pencil icon on its card to open the editor and read the image tag.

## Paying less without overcommitting

Two levers, in the order most people should pull them.

**Rent on demand first, convert later.** Reserved instances cut the hourly rate by up to 50% through prepayment, and any on-demand instance can be converted to reserved at any time. That means you can validate that a host is reliable and that your workload fits the card before committing a cent of prepaid credit.

**Size the disk honestly.** Estimate your dataset plus checkpoints plus environment, then add headroom. The savings from a tight disk are erased the first time you have to rebuild.

## The one-line CLI filter worth knowing

The web search page covers the common filters. The CLI adds sorting, which matters when you're comparing dozens of offers. This command returns rentable, verified single RTX 4090s with a direct port, ranked by deep-learning performance per dollar:


vastai search offers 'gpu_name=RTX_4090 num_gpus=1 verified=true direct_port_count>=1 rentable=true' -o 'dlperf_usd-'


Reading the parameters: `gpu_name` is the card model, `num_gpus` the count, `verified=true` restricts results to verified hosts, `direct_port_count>=1` requires at least one direct port, and `rentable=true` hides offers you can't book right now. The `-o 'dlperf_usd-'` sorts by performance per dollar, and the trailing minus means descending.

## Which setup fits you

Single card for inference or a small fine-tune: rent one on-demand instance with an `[Automatic]` template, top up $5, and delete it when the job finishes. Long-running training over weeks: start on demand, confirm the host behaves, then convert to reserved for the discount. Chasing a 50-series card: verify the template's image tag before you search, and leave the Docker image alone once you're in.

Two things to confirm before you press Rent: the disk size, because it's locked in forever, and the template version tag, because it decides which GPUs you're even allowed to see.

👉 [Start with a $5 top-up and a single on-demand card](https://cloud.vast.ai/create/?ref_id=893641)
