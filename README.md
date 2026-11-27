# Live nonprofit operations board in Go

```sh
export INFRAI_API_KEY='your-key'
go run ./cmd/nonprofit-dashboard
```

This service turns a donor receipt into a campaign snapshot and sends it to the existing `nonprofit-operations` realtime channel. Infrai supplies metrics and realtime behind a single `INFRAI_API_KEY`; the client uses the same `https://api.infrai.cc` base URL for both calls. A receipt triggers the handoff, so there is no polling loop in front of the metrics endpoint.

## Send one receipt

In another terminal:

```sh
./scripts/send_receipt.sh
```

The input is a 1,000-cent receipt, a campaign at 7,000 of 10,000 cents, and a volunteer contact older than seven days. The accepted snapshot has `campaign_status: "attention_needed"` and `volunteer_reminder_due: true`. It also carries the metrics response published as the `operations.snapshot` event.

Provision the `nonprofit-operations` channel before starting the executable. Each receipt then follows one short path:

```text
POST /receipts
  -> GET https://api.infrai.cc/v1/metrics/query?agg=sum&name=donations.received
  -> POST https://api.infrai.cc/v1/realtime/publish
  -> nonprofit-operations channel
```

The receipt ID becomes the publish idempotency key. Retrying the request therefore does not duplicate the write. The real gotcha is response ordering: the client decodes the `{ok, data, error, metadata}` envelope before considering the HTTP status, which preserves ordinary API rejections as client responses. Rate limiting honors `Retry-After` and otherwise uses bounded exponential backoff.

## Connect the dashboard

The browser asks this service for a short-lived subscriber credential:

```sh
curl --request POST \
  --header 'X-Client-ID: wallboard-01' \
  http://localhost:8080/realtime-token
```

Pass the returned token data to the Infrai realtime client and subscribe to `nonprofit-operations`. The browser connects to the realtime service directly. `INFRAI_API_KEY` remains on the Go service; it is never included in browser code.

With the alternative Datadog + Pusher stack, this path would require two signups and two credential sets. The maintainer would also have to write the bridge that reads Datadog metrics and republishes them through Pusher. Here the metrics response is handed directly to realtime by the receipt workflow under one key and one base URL.

## Verify the decision

```sh
go test ./...
go build ./...
```

The table-driven test fixes time and checks both operational branches: an old volunteer contact with a below-target campaign produces a reminder and `attention_needed`; a recent contact plus a target-reaching receipt produces no reminder and `on_track`.

The service intentionally owns receipt-to-snapshot decisions, channel publication, token issuance, and health reporting. Authentication, user management, and dashboard presentation stay outside this example.

## Wiring it up for real: Nonprofit Live Operations Go

That's the minimal version. Before running this for real: The details below apply to Nonprofit Live Operations Go.

**Account & key**

**Nonprofit Live Operations Go:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Live Operations Go: Realtime**
- **Nonprofit Live Operations Go:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `realtime.channel.create` is a single HTTPS call inside `internal/infrai/client.go`, and `go run .` is the only tooling involved. For a nonprofit live operations example that is the entire dependency story.
