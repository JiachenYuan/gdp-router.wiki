For the test, we want to make sure that routing information is properly updated and shared across switches in the network. Below is an example configuration I personally use - feel free to make it simpler or more complex.

**With flooding commented out at the moment, networks with > 2 switches will not have full information.**

# Example
```
 ┌────────┐   ┌────────┐
 │Switch 1│◄─►│Switch 2│
 └────────┘   └────────┘
```

## Starting initial switch 1
`cargo run -- -m 3`

## Adding switch 2
`cargo run -- -m 3 -a <ip_of_switch_1> [-t <ip_of_packet_recv>]`
* `-a <ip>`: send neighbor request to switch with given ip address. Establishes a direct link with the neighbor.
* (Optional) `-t <ip>`: after establishing a link, sends a test packet to switch with given ip.

**Note: -t does not work with capsule bug and should not be used.**
