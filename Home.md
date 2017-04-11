Fork notes

## Changes

* added `wait` option so the stream periodically flushes
* written in ES6 syntax
* does not reassign `this.queue` to avoid losing data
* `getPartitionKey` now returns consistent `'0'` by default so data stays in order. You can still override this logic.
* [ ] events emitted when kinesis fails