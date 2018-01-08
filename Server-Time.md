All timestamps used by the server use what will be referred to as "server time". This is an integer representing the number of milliseconds since the server started.
Unlike a "wall clock", this timestamp is guaranteed to be "monotonically nondecreasing" which means you will never receive a timestamp less than a previous timestamp you received.

Note that this timestamp is the time something was processed on the server, and while websocket events are always guaranteed to be sent in the correct order, action responses are subject to network latency and _may_ arrive out of order.

Timestamps given for events that will occur in the future generally represent the _earliest_ time the event might occur. While the server will attempt to generate an event close to the given timestamp, it may occur after the estimated time and is guaranteed to not occur before. These timestamps are given to allow things like animations that only require a close estimate.