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
`cargo run -- -m 3 -a 128.32.37.69 -t 128.32.37.69 `