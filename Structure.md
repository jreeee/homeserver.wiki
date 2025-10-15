## overall structure

```
┌──────────────────┐                      ┌────────┐ 
│       router     │──────────────────────│ switch │
│ ┌──────────────┐ │                      └────────┘
│ │  wiregurard  │ │                  ┌─────┘    │
└─┴──────────────┴─┘┅┅┅             │          │
    ┇        ┇         ┇            │          │
    ┇        ┇         ┇            │          │
┌───────┐ ┌────────┐ ┌───────┐   ┌─────────┐ ┌────────┐
│ phone │ │ laptop │ │ pi02w │   │ desktop │ | server │
└───────┘ └────────┘ └───────┘   └─────────┘ └────────┘
```

the setup really isn't very complex but i always wanted to make an ascii diagram so there's that.

---

The switch connects the server and desktop to the router with 1Gbit/s 

all other devices are connected using either 2.4 or 5GHz wlan

lastly wireguard is optional and router based and usually not active while i'm at home