---
myst:
  html_meta:
    description: Require a secret request header that only Cloudflare adds, so NGINX
      rejects traffic that reaches your Hypernode directly and skips Cloudflare protection.
    title: Block Requests That Bypass Cloudflare With a Secret Header | Hypernode
---

# Block Requests That Bypass Cloudflare With a Secret Header

When your domain is proxied through Cloudflare, visitors reach your Hypernode via the Cloudflare network. The IP address of your Hypernode can still be discovered, for example through internet-wide scans or old DNS records. Requests sent straight to your Hypernode skip everything Cloudflare offers: the WAF, bot protection and rate limits do not apply to them.

You can block this direct traffic by requiring a secret request header. Cloudflare adds the header to every request it forwards to your Hypernode, and NGINX rejects every request that does not carry the header with the correct value. A visitor who bypasses Cloudflare does not know the secret and receives a `403 Forbidden` response.

This method verifies a request header. An alternative is [Authenticated Origin Pulls](../../hypernode-platform/ssl/how-to-use-a-custom-ssl-certificate-on-hypernode.md#restrict-origin-access-with-authenticated-origin-pulls), where your Hypernode verifies the client certificate that Cloudflare presents. You can combine both methods.

## How It Works

Two parts work together:

1. A [Cloudflare Request Header Transform Rule](https://developers.cloudflare.com/rules/transform/request-header-modification/) adds a secret header to every request Cloudflare forwards to your origin.
1. Custom NGINX configuration on your Hypernode rejects every request that does not carry this header with the expected value.

Requests through Cloudflare carry the header and are served as usual. Requests sent directly to your Hypernode do not carry the header and receive a `403 Forbidden`.

## Before You Start

- Your domain must be proxied through Cloudflare and your shop must work through Cloudflare first. See [How to Use Cloudflare with Hypernode](how-to-use-cloudflare-with-hypernode.md).
- The check protects the hostnames in the Cloudflare zone where you create the rule. Hostnames that do not route through that zone, such as the `example.hypernode.io` hostname of your Hypernode or staging URLs, do not receive the header and will receive a `403` after you enable the check.

## Step 1: Generate a Secret Token

Generate a long random token, for example on your Hypernode:

```bash
# Generate a 64-character random token
openssl rand -hex 32
```

Treat this token as a password. Anyone who knows it can send requests directly to your Hypernode while pretending to come through Cloudflare.

## Step 2: Add the Secret Header in Cloudflare

1. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com/) and select your domain.
1. Go to **Rules** > **Overview**.
1. Select **Create rule** > **Request Header Transform Rule**.
1. Enter a descriptive rule name, for example `Hypernode Origin Protection`.
1. Under **When incoming requests match**, select **All incoming requests**. This covers every proxied hostname in your zone, including `www` variants.
1. Under **Modify request header**:
   - Select **Set static**.
   - For **Header name**, enter `X-Hypernode-Origin-Protect`.
   - For **Value**, enter the token you generated in step 1.
1. Select **Deploy**.

Cloudflare now adds the header to every request it forwards to your Hypernode. Your shop keeps working as before: nothing changes until you add the NGINX check in the next step.

## Step 3: Check the Header in NGINX

Log in to your Hypernode using SSH and create a custom NGINX configuration file:

```bash
# Create a custom NGINX configuration file
vi /data/web/nginx/server.origin-protect
```

Add the following content and replace `your-secret-token` with the exact value from your Cloudflare rule:

```nginx
# Reject requests that did not pass Cloudflare
if ($http_x_hypernode_origin_protect != "your-secret-token") {
    return 403;
}
```

NGINX converts the header name to the variable name: `X-Hypernode-Origin-Protect` becomes `$http_x_hypernode_origin_protect`, in lowercase and with dashes replaced by underscores.

Save the file. The [NGINX config reloader](../../hypernode-platform/nginx/how-to-use-nginx.md#nginx-config-reloader) validates the configuration and reloads NGINX automatically. Check `/data/web/nginx/nginx_error_output` afterwards. An invalid configuration is not applied, a valid one is live within seconds.

```{note}
Are you using [Hypernode Managed Vhosts](../../hypernode-platform/nginx/hypernode-managed-vhosts.md#managing-configuration-files)? A file in `/data/web/nginx` applies to all vhosts on your Hypernode. To protect a single website, place the file in the directory of that vhost instead, for example `/data/web/nginx/example.com/server.origin-protect`.
```

## Step 4: Test the Configuration

First test through Cloudflare. Use an uncached page or a temporary cache bypass rule, so the request actually reaches your Hypernode instead of being answered from the Cloudflare cache:

```bash
# Request the site through Cloudflare: should return 200
curl -sI https://example.com/ | head -n 1
```

```text
HTTP/2 200
```

Then test direct access to your Hypernode from your own computer. Replace `example.com` and `203.0.113.10` with your hostname and the IP address of your Hypernode:

```bash
# Request the origin directly, bypassing Cloudflare: should return 403
curl --noproxy '*' --resolve example.com:443:203.0.113.10 -k -sI https://example.com/ | head -n 1
```

```text
HTTP/2 403
```

The `--resolve` option sends the request to the IP address of your Hypernode while keeping the hostname and TLS server name intact, so you test exactly what a bypassing visitor would do. The `-k` option skips certificate verification for this diagnostic test, which is useful when you use a [Cloudflare Origin CA certificate](../../hypernode-platform/ssl/how-to-use-a-custom-ssl-certificate-on-hypernode.md#use-a-cloudflare-origin-ca-certificate).

The expected result: `200` through Cloudflare, `403 Forbidden` when connecting directly.

## Requests That Stop Working Without the Header

Every request that does not pass through Cloudflare now receives a `403 Forbidden`. Check whether you depend on any of the following, and update them to send the header or to reach your shop through Cloudflare:

- Monitoring or uptime checks that connect to your Hypernode directly
- Integrations configured against the origin IP address or a non-proxied hostname
- Requests to your Hypernode's own hostnames, such as `example.hypernode.io` and staging URLs

Your NGINX access logs show which sources receive `403` responses after you enable the check.

## Keep the Token Secret

- Keep the token out of public repositories, screenshots and URLs.
- If the token leaks, generate a new one and update the Cloudflare rule and the NGINX file at the same time, so requests keep carrying a valid header.
- If you no longer use the protection, remove both sides.

## Changing or Removing the Protection

Remove the NGINX check before you change the Cloudflare side. If you disable the Cloudflare rule or switch a hostname to DNS only while the check is still active, those requests no longer carry the header and your visitors receive a `403 Forbidden`.

To disable the check, rename or remove `/data/web/nginx/server.origin-protect`. The config reloader picks up the change automatically and direct access is possible again.
