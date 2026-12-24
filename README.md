# Example Taps

A Tap connects a data source your team uses to Elk. Each file here is a
complete Tap bundle you can copy, change for your own source and check on
your own machine before you submit it. Every value in them is invented: no
real account, project, host or person is named, and no file holds a key.

- [`mixpanel-insights.json`](mixpanel-insights.json) reads Mixpanel saved
  reports, turning date-keyed results into one record per row and day
  (`record.date_keys`).
- [`mixpanel-export.json`](mixpanel-export.json) reads Mixpanel's raw event
  export, newline-delimited JSON read incrementally by date
  (`record.json_lines`).
- [`loki.json`](loki.json) reads Grafana Loki logs, stream values with
  nanosecond timestamps paged forward by time (`record.stream_values`).
- [`prometheus.json`](prometheus.json) reads Prometheus queries and scrape
  targets as instant-vector samples (`record.metric_samples`).
- [`jira-two-way.json`](jira-two-way.json) is Jira both ways: the read side as
  a Tap, plus the writes the connector may make back (`customer-twoway-v1`).
  **Elk does not take two-way Taps from customers yet.** You can check this one
  offline, but submitting it is refused. The other four can be submitted.

## Check a Tap offline

Download the validator for your machine and its checksum file, check the
checksum, then give it your bundle on standard input:

```sh
shasum -a 256 -c tapvalidate_<version>_<os>_<arch>.sha256
chmod +x tapvalidate_<version>_<os>_<arch>
./tapvalidate_<version>_<os>_<arch> --version
./tapvalidate_<version>_<os>_<arch> < mixpanel-insights.json
```

Builds are for macOS and Linux, on Intel and Apple/ARM processors
(`darwin_amd64`, `darwin_arm64`, `linux_amd64`, `linux_arm64`).

**Download location:** the Releases page of this repository. Each release carries the four builds, one `.sha256`
file per build, a combined `SHA256SUMS`, and these examples as an archive.

The validator prints a verdict as JSON and exits `0` when the bundle is
accepted (`"state": "ready_to_connect"`) and `1` when it is rejected; a
rejected verdict names each finding and how to repair it. It never reads a
key, never resolves a hostname and never makes a network request: it runs
your Tap against the synthetic responses in the bundle's `fixtures`, so you
can repair a bundle as many times as you need without using your workspace's
submission allowance.

`--version` names the contract versions the build validates:
`customer-tap-v1` bundles under the `signal-tier0-v1` interpreter and the
`public-read-v1` policy, and `customer-twoway-v1` bundles under the
`declared-write-v1` policy. When you submit a `customer-tap-v1` bundle, Elk
checks it again against the same versions.

## Make your own

1. Copy the example closest to your source.
2. Change the manifest: `base_url`, the `test` call, each capability's path
   and query, and how records are read.
3. Replace the fixtures with invented responses in the shape your source
   returns, and the expected records the Tap should produce from them. Never
   paste a real response: fixtures are part of what you submit.
4. Run the validator until it accepts the bundle, then submit it from Elk.
   You paste your own key in Elk when you connect; it is never part of a
   bundle.

What a bundle may contain, field by field, is the customer Tap contract that
ships with Elk's Tap authoring guide.

## Licence

Apache-2.0: see `LICENSE`. The validator builds also contain open-source code
under its own licences: see `THIRD_PARTY_NOTICES`.
