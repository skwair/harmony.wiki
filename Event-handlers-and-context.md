Event handlers are functions or methods you use as arguments to `OnXxx` (e.g.: [`OnMessageCreate`](https://godoc.org/github.com/skwair/discord#Client.OnMessageCreate)) methods of an Harmony [`Client`](https://godoc.org/github.com/skwair/discord#Client). Think of them as callbacks.

Those handlers have no notion of `context.Context` simply because their caller have no idea when they should cancel them. But, since [they run in a separate goroutine](https://github.com/skwair/harmony/blob/dcbc559f1f3d9e24906cf5d9d3857b4f59d8f6e0/dispatch.go#L349) and to prevent resource leaks, if you happen to use methods/functions that take `context.Context` as a parameter, then a good practice would be to create a `context.WithTimeout` at the root of your event handler.

Here is an example:

```go
func (b *bot) onNewMessage(m *harmony.Message) {
	// Set a reasonable value here, depending on what you are doing.
	// If you are just replying to a message, then a 30 seconds timeout
	// is a fairly good value. Better have an error than having this goroutine
	// leak forever.
	ctx, cancel := context.WithTimeout(30*time.Second)
	defer cancel()
 
	if _, err := b.client.Channel(m.ChannelID).SendMessage(ctx, "message"); err != nil {
		log.Println(err)
	}
}
```
> The above snippet is extracted and adapted from [this example](https://github.com/skwair/harmony/blob/master/examples/01.pingpong/main.go).

Another solution could be to inject your own `http.Client` when creating your `Client` with the [`WithHTTPClient`](https://godoc.org/github.com/skwair/discord#WithHTTPClient) option of the [`NewClient`](https://godoc.org/github.com/skwair/discord#NewClient) function, using `http.Client` timeout mechanisms. Follow [this link](https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/) for more information.
