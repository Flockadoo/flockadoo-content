# Your flock, at its own address

![your-flock.flock.flockadoo.ai, written large](../images/flock-address-cover.png)

Every flock can now have its own API endpoint, such as `your-flock.flock.flockadoo.ai`. Give it to your customers, and their calls try your flock first.

## Why we built it

Until now, every developer called `core.flockadoo.ai`, and the router picked a flock. If you brought your own customers to Flockadoo, you had no way to send their calls to your machines.

A flock address fixes that. It is your own name on the network, and the calls that come through it are yours.

## How it works

![A call to a flock address tries your flock first, and goes to other flocks only when yours can't serve it](../images/flock-address-routing.png)

A flock address works exactly like `core.flockadoo.ai`: the same API key, the same models and the same request format. The only difference is which flock is tried first.

- If your flock can serve the model within the customer's max price, it serves the call.
- If your flock is busy, offline or paused, or does not have the model, the call goes to the marketplace, as it would on `core.flockadoo.ai`.
- The customer pays the price set by the flock that served the call. The address changes how the fee is split, not what anyone pays.

> An address never stops a call that core.flockadoo.ai would serve.

For a developer, switching is one line: the base URL.

```bash
curl https://your-flock.flock.flockadoo.ai/v1/chat/completions \
  -H "Authorization: Bearer $FLOCKADOO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen/Qwen2.5-7B-Instruct", "messages": [{"role": "user", "content": "Hello"}]}'
```

In an OpenAI client, set the base URL to `https://your-flock.flock.flockadoo.ai/v1`.

## What you earn

You pay a lower fee on the calls your own flock serves through your address. When another flock serves them, you still earn a share for bringing the customer. For a customer who spends $100 through your address:

| Who serves the call | The flock that served | You, as the address owner | Flockadoo |
|---|---|---|---|
| Your own flock | $98 (you) | | $2 |
| Another flock | $95 (that flock) | $1 | $4 |
| A call through core.flockadoo.ai, for comparison | $95 | | $5 |

Rates can change. The **My Addresses** page always shows the ones in force.

## What it costs

- **$5, once**, from your wallet. There is no renewal.
- You need at least $10 in your wallet to buy one, and you can own up to five.
- You do not need a flock to buy or keep an address. One that points at no flock sends its calls to the marketplace, and you still earn your share.

An address is yours for good. It cannot be deleted or renamed, so pick the name with care. You can point it at a different flock at any time.

## Get yours

Open **My Addresses** in the dashboard, under **My Flocks**, type a name and buy it. The [flock addresses guide](https://docs.flockadoo.ai/provider/flock-addresses/) has the details, and developers can read [using a flock address](https://docs.flockadoo.ai/consumer/flock-addresses/).
